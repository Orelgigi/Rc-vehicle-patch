# RC Vehicle for Raspberry Pi 5

This patch adds the `rc-vehicle` package to Buildroot. The Raspberry Pi 5
starts the controller automatically at boot, and the operator can access
its menu over SSH.

Monit supervises the controller and provides automatic recovery after
process failures. A successful exit through the controller menu initiates
an orderly Raspberry Pi shutdown.

## Source and target

| Component | Source |
| --- | --- |
| Buildroot base | [`rpi-buildroot-2026.08.tar.gz` on Google Drive](https://drive.google.com/file/d/1mkgeWH0U-tEYwauwqbapVBqChGY1iXyW/view?usp=sharing) |
| Controller | [Orelgigi/Rc-vehicle](https://github.com/Orelgigi/Rc-vehicle) · Git tag [`v1.0`](https://github.com/Orelgigi/Rc-vehicle/tree/v1.0) |
| Target | Raspberry Pi 5 · AArch64 |

The patch was created against the **Buildroot 2026.08 distribution provided at the start of the Embedded Linux course**. Apply it to a fresh copy of the archive linked above. The patch uses the course's `trn_raspberrypi5_defconfig` and `logtel-overlay`.

## Changes to the Buildroot tree

The patch modifies four files (`M`) and adds seven (`A`). Paths are relative to the extracted Buildroot directory.

```text
rpi-buildroot-2026.08/
├── board/raspberrypi/
│   ├── config_5.txt                          M
│   ├── permissions.txt                       A
│   └── logtel-overlay/etc/
│       ├── init.d/
│       │   ├── S00rc-logs                    A
│       │   └── S30rc-vehicle                 A
│       ├── monitrc                           A
│       ├── syslog-ng.conf                    A
│       └── wpa_supplicant.conf               M
├── configs/
│   └── trn_raspberrypi5_defconfig            M
└── package/
    ├── Config.in                             M
    └── rc-vehicle/
        ├── Config.in                         A
        └── rc-vehicle.mk                     A
```

### Controller package

| File | Purpose |
| --- | --- |
| `package/Config.in` | Makes the controller selectable under **Target packages → Miscellaneous** in Buildroot. |
| `package/rc-vehicle/Config.in` | Defines `BR2_PACKAGE_RC_VEHICLE` and requires thread support, `libgpiod` for GPIO, `c-periphery` for PWM and `ncurses` for the terminal menu. |
| `package/rc-vehicle/rc-vehicle.mk` | Fetches `v1.0` from GitHub, cross-compiles the `rc_vehicle` target with Buildroot's compiler and installs it as `/usr/bin/rc_vehicle` in the image. |

### Board and system configuration

In the course tree, `board/raspberrypi5` links to `board/raspberrypi`. Both paths refer to the same board files.

| File | Purpose |
| --- | --- |
| `configs/trn_raspberrypi5_defconfig` | Selects the controller, its services and the permission table. Enables Dropbear for SSH, SFTP for file transfers, NTP for clock synchronization, `ntpq` for time queries and `Asia/Jerusalem` for local timestamps. |
| `board/raspberrypi/config_5.txt` | Enables the `pwm-2chan` overlay so GPIO12 controls the drive motor's enable input (ENA) and GPIO13 controls the steering motor's enable input (ENB). |
| `board/raspberrypi/permissions.txt` | Sets root ownership, restricts `/etc/monitrc` to mode `0600` and makes both startup scripts executable with mode `0755`. |

### Startup, shutdown, logging and Wi-Fi

Buildroot copies the contents of `board/raspberrypi/logtel-overlay/etc/` into `/etc/` on the Raspberry Pi.

| Overlay file | Purpose |
| --- | --- |
| `init.d/S00rc-logs` | Prepares log directories before syslog-ng starts. A 1 MiB RAM filesystem keeps vehicle logs off the SD card. |
| `init.d/S30rc-vehicle` | Starts Monit at boot and launches the controller in a detached GNU Screen session named `vehicle`. Following a successful controller exit, it requests Monit termination and initiates an orderly Raspberry Pi shutdown using `/sbin/poweroff`. |
| `monitrc` | Checks the controller every second. Monit starts it after three consecutive checks without a running process and restarts it after two consecutive checks with fewer than three threads. |
| `syslog-ng.conf` | Routes the controller's `local0` messages to `/run/rc-logs/files/vehicle.log`. It rotates the log at 256 KiB and keeps two archives alongside the active file. |
| `wpa_supplicant.conf` | Sets the Wi-Fi country code and network priorities so the Pi can automatically connect to a configured network for SSH access. |

## Build the image

**Oracle Linux VM / Host** — Place the course archive and the original `rc-vehicle.patch` from the Linux VM in the same empty directory. Run each command there as a regular user with network access, continuing only when the previous command succeeds.

```bash
tar -xzf rpi-buildroot-2026.08.tar.gz
cd rpi-buildroot-2026.08
git apply ../rc-vehicle.patch
make trn_raspberrypi5_defconfig
make
```

Buildroot fetches the controller during `make` and includes it in **`output/images/sdcard.img`**, the image to write to the microSD card.

## Open the controller menu

**Raspberry Pi 5 / Target** — After boot, connect over SSH and attach to the running session.

```sh
screen -r vehicle
```

To follow the controller log, open a second SSH session and run `tail -f /run/rc-logs/files/vehicle.log`.

## Controller shutdown and recovery

The startup script distinguishes between a successful controller exit
and an unexpected process failure using the application's exit status.

| Event | System behavior |
| --- | --- |
| Stop Vehicle | Both motors stop while the controller remains active. |
| Successful Exit | The controller releases its hardware resources, Monit is asked to terminate and the Raspberry Pi begins an orderly shutdown. |
| Unexpected process failure | Monit remains active and automatically relaunches the controller according to its monitoring rules. |
| Fewer than three threads | Monit restarts the controller after two consecutive failed checks. |
| SSH disconnection | The controller continues running inside the detached GNU Screen session. |

### Controlled shutdown

1. Select **Stop Vehicle**.
2. Verify that the vehicle has stopped.
3. Disconnect motor power.
4. Save any required vehicle logs.
5. Select **Exit**.
6. Wait for the Raspberry Pi to complete its shutdown before
   disconnecting its power supply.

The shutdown sequence is managed by `S30rc-vehicle` inside the
GNU Screen session.

```sh
/usr/bin/rc_vehicle && monit -c /etc/monitrc quit && /sbin/poweroff
