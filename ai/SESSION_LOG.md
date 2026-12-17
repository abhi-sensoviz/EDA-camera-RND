# Session log (2026-10-13)

A record of each request and its outcome, in order. Work on our internal
application is summarised here; its details are kept privately.

## 1. TRIG / TUNE buttons, autofocus, internet for the camera

**Asked:** how the TRIG and TUNE buttons and autofocus work, and how to get internet to the camera, which has no Wi-Fi.

**Found:**
- The datasheet says only that the buttons need an SDK callback.
- EDATEC's online user manual adds:
  - TUNE = GPIO20, intended for one-press autofocus; TRIG = GPIO12.
  - Holding TRIG at power-on enters eMMC flashing mode.
  - Focus is `eda.setLiquid(0..46000)`. There is **no autofocus routine**: you sweep and score sharpness yourself.
- **Internet:** `aic3000-backup/docs/ED-AIC3000_Ubuntu_Internet_Sharing_Setup_Guide.txt` describes NetworkManager "shared" mode on the PC.
- **Simpler alternative, recommended but not applied:** run the shared profile on 192.168.1.11/24, and give the camera's static profile gateway and DNS 192.168.1.11. The camera then keeps its address.

## 2. Image processing

**Asked:** whether the SDK includes image-processing algorithms.

**Answer:** no. The SDK is `ed-aic3x00-lib` (I/O, lights, lens) plus picamera2 (capture, exposure, gain).
- Bring your own OpenCV, barcode or AI library.
- The CM5 has no NPU.
- An OpenCV example was given: capture → threshold/contours → status LED / DO.

## 3. `autoFocus.py`

`aic3000-backup/user-files/Desktop/autoFocus.py` is an SDK-based script:
- **Preview:** a QTGL preview window.
- **TUNE:** coarse then fine `setLiquid` sweep with exposure locked.
- **TRIG:** full-resolution photo.

The user's first run of the earlier version reported `focus = 44000`.

## 4. Reverse-engineering EDATEC's library over SSH

- **Logged in** with the factory account from the EDATEC manual.
- **Disassembled** `libeda_io2.so` (`objdump`, `nm`, `strings`, on the camera). Findings:
  - `setLiquid` is one I2C transaction to 0x18 on `/dev/i2c-1`.
  - The buttons and DI1 are wiringPi interrupts on both edges.
  - `setup()` takes over GPIO 7/12/13/16/17/20/21/22/27 and the light MCU serial port.
- **Verified the lens protocol on hardware** (`research/lens_probe.cpp`): raw and vendor reads and writes agree in both directions.
- **Measured the write → read-back latency** (`research/lens_latency.c`): 1.5–3 ms.
- **Integration:** a liquid-lens focus mode was added to our internal vision application (private), and tested on the unit.

## 5–6. Application integration (private)

Further integration work and repository maintenance on the internal
application, kept in its private repository.

## 7. Trixie, cloning, and the firmware backup

**Asked:** does the camera support Trixie, should the OS be cloned or freshly flashed, plus back up EDATEC's files and give a plan.

**Camera:** CM5 Rev 1.0, 32 GB eMMC (29.1 GiB), Bookworm, kernel 6.12.25, bootloader 2026-05-26, `BOOT_ORDER=0xf2461`.

**EDATEC:**
- Trixie is "temporarily not supported".
- Their apt repo has one `stable` suite (codename buster) for every OS.
- `ed-aic3x00-lib` declares no dependencies.
- Its `postinst` only writes `98-com.rules`, appends stock overlays to `config.txt`, and copies an unused `ed-imx477.dtbo` (an old copy of the stock overlay).

**Backed up** into `aic3000-backup/`:
- system config and hardware dumps;
- inventory;
- checksums of every vendor file.

EDATEC's own files, plus the disassembly, are kept privately; see the backup
README for where to download them.

**Recommended:** a full eMMC image via `rpiboot`, then a fresh Trixie install rather than cloning. The plan is in `OS_MIGRATION_PLAN.md`; the imaging is automated in `tools/backup_emmc.sh`.

## 8. Pin mapping, this folder, the migration plan

- **Pin mapping:** `ED-AIC3000_PIN_MAPPING.md`. The manual confirmed DI1 17, DO1 22, DO2 27, fault 21, status 16 normal / 7 abnormal, TRIG 12 and TUNE 20, and supplied the M12 wire colours.
- **Trigger polarity:** the inputs read high when idle, so software that triggers on a rising edge may fire at the end of a pulse. To be checked.

## 9. "Is it really a liquid lens?" and the optical tests

- **First test** (`research/lens_optical_test.py`): the camera faced a blank ceiling, so the curve was flat and the result inconclusive.
- **Direct-control test scripts:** `camera-tests/test_lights.py` and `camera-tests/test_autofocus.py`, with no SDK, using pyserial, smbus2, gpiozero and picamera2.
- **Light MCU without the SDK:** answered `D-\r\n` with `ff 15 01 0d 0a`.
- **Live view added to both scripts:**
  - QTGL works through Xwayland (`QT_QPA_PLATFORM=xcb`); native Wayland crashes.
  - The GL preview rejects `RGB888`. This crashed the first live-view version; it was fixed with `XBGR8888`.
  - Over SSH, the scripts set `DISPLAY` and `XDG_RUNTIME_DIR` themselves.
  - Checked with `grim` screenshots on the unit.
- **User sweeps with a detailed target:** focus peaks at codes **42000** (221×) and **40000** (229×). The liquid lens is proven to work (`findings/`).
- **User report:** the light and focus test scripts work.

## 10. Developer guide

`ED-AIC3000_DEVELOPER_GUIDE.md`: everything needed to write software from
scratch without the SDK, with Python and C examples.
- **Python:** the `Lens` and `LightMcu` classes were run on the unit.
- **C:** the lens and serial examples compile with `-Wall -Wextra`. The libgpiod v2 example is untested (Bookworm ships v1).

## 11. This repository

Everything except the eMMC images and the sensitive items went into the public
repository `EDA-camera-RND`. The items kept local only:
- EDATEC binaries, `.deb` files, manuals and disassembly;
- the camera's serial number and MAC address;
- internal application details.

The excluded files stay locally as `*.private.*` copies and in ignored paths
(see `.gitignore`).

## 12. Slow web UI, full disk, clock and mDNS (2026-12-16)

**Asked:** why the application's web UI was slow to take control of the
camera, whether the camera runs the latest application code, and to free
space and fix what was found. The application side is summarised here; its
details are in `APP_2026-12-16.private.md` (local only).

**Found and done:**
- **Slow UI:** the application's own data store had grown to 8.6 GB. Every
  page load read all of it from eMMC, freezing the application for about 50 s.
  It was fixed in the private repository and deployed; the store is now 6.4 MB.
- **Disk:** 93% full (2 GB free). 6.6 GB was failed-inspection frames saved
  with no limit, 8.6 GB the data store above. Both were archived to the PC and
  cleared, along with the apt cache. Now **38%** (17 GB free).
  - **Lesson:** on a nearly full disk, a large SQLite `DELETE` in WAL mode
    needs free space roughly the size of what it deletes. One wrote 2.1 GB of
    WAL, filled the disk to 100% and was rolled back. Copy the rows you keep
    into a new file instead.
- **mDNS:** the unit publishing the camera's name gave up when there was no
  default route (the camera wired straight to a PC), and `avahi-publish` was
  not installed at all. The unit now falls back to the eth0 address, and
  `avahi-utils` 0.8-16 was installed from the Debian trixie archive (signature
  and hashes checked). The camera now answers to its name.
- **Clock:** the camera was 28 days behind (18 Nov on 16 Dec). The RTC has no
  backup battery (`rtc0` reads 1970). With no default route there is no NTP,
  so the clock resumes from the last saved time at each boot. Left as is for
  now (see `OPEN_ITEMS.md`).
- **Camera frames:** about one capture a minute got no frame within 720 ms
  during continuous inspection. The kernel logged no CSI errors and the
  application's stream restart and retry recovered every time. Still to
  investigate (see `OPEN_ITEMS.md`).
- **Dispatch clean:** first a full live backup of the eMMC
  (`predispatch-live-20261216-1648`, 4.5 GB, checksum verified; deleted once
  master v1.2 was captured). Then the run history, logs, saved frames, the
  journal, shell histories and caches were cleared, keeping the setup (models,
  taught data, login, keys, TLS, the field SSH key). Not the golden-image
  seal. Services came back up and the disk is at 38%. The temporary
  passwordless-sudo rule was removed, and `sudo -n` now fails.
- **Master v1.2, to burn onto five more cameras:** the program's saved
  features were removed, and the taught data and history were cleared again.
  147 unused desktop packages were removed; Chromium, VNC and every build
  dependency were kept. A from-scratch build on the camera passed (527 steps,
  15 min). Captured as `master-v1.2-live-20261216-1736` (4.44 GB, checksum
  verified; see `master-os-backup/README.md`). Every clone keeps the master's
  hostname, keys and 192.168.1.10: fine one camera per network, otherwise
  change each camera's address or use a sealed golden image. The temporary
  sudo rule was removed again.

## 13. 64 GB units, and storage the operator controls (2026-12-17)

**Asked:** why flashing the master image onto a 64 GB unit failed, whether
the disk then needs growing, and how saved images and logs grow. Then: make
everything that grows on the camera limited and controllable from the
application's web UI, keep a system log for crashes, add an inspection report
(which feature failed, with which algorithm and what it measured, fail rate),
and deploy it. The application side is in `APP_2026-12-17.private.md` (local
only).

**Found and done:**
- **64 GB units:** `tools/flash_emmc.sh` accepted only the 32 GB eMMC. It now
  accepts both sizes and, on a 64 GB unit, grows the root partition after the
  verify (see `master-os-backup/README.md`). `df -h` then shows 56–57G for
  the root filesystem: the eMMC holds 62.6 billion bytes (58.3 GiB, and `df`
  counts in GiB), less the boot partition and filesystem overhead.
- **What could fill the disk:** saved inspection images were only trimmed at
  startup, the application log was never rotated, OCR training crops and the
  command audit table had no limit. All four are now bounded.
- **New in the application** (built in its private repository and deployed):
  - **Saved images:** a size limit set in the web UI (default 2 GiB), oldest
    deleted first, and nothing written when the disk has under 2 GiB free.
    Browse, view, download and delete from the browser.
  - **System log:** kept on disk in rotating files with a size limit (default
    50 MiB) and an on/off switch. Crashes are written with a backtrace, and a
    run that ended without a clean stop (crash, power cut, kill, out of
    memory) is detected at the next start and listed.
  - **Inspection report:** every part with its result and, per feature, the
    algorithm, verdict, measured value and limits. Summary by time range
    (fail rate, failures by feature, trend), part list, CSV and PDF export,
    delete by range or all, on/off switch and a part limit.
- **Deployed on the camera:** built natively, 40 of 41 tests passed (the
  failing one predates this work), installed and restarted. Checked: the new
  pages are served, the routes answer, the log and report files are written,
  and a normal restart is not reported as a crash. The temporary sudo rule was
  removed again; `sudo -n` fails.
- The camera clock is still about a month behind (left as is).

## 14. Camera clock, and master v1.3 in minimum size (2026-12-17)

**Asked:** a fix for the camera clock running about a month behind; then a
new master image to burn more cameras, as small as possible and grown on
each camera afterwards. The application side is in
`APP_2026-12-17.private.md` (local only).

**Found and done:**
- **Clock:** the RTC has no backup battery (it reads 1970 at every boot) and
  the line network has no time server, so after a power cut the camera
  carries on from the time it last saved and falls behind by every
  switched-off spell. The application can now set the camera clock from the
  browser's ("Set camera clock to this computer's time" on the System page
  and in the Reports clock warning), for engineers, with sessions and the
  control lease kept across the step. The service may set the clock and
  nothing else. Set on the master the same day. A clock battery, if the
  carrier has a socket for one, would make it unnecessary.
- **Dispatch clean before capture:** run history, reports, logs, saved
  images, journal, shell histories and caches cleared; every uploaded AI model
  (10, 655 MB) removed on request; setup, login and keys kept.
- **Master v1.3:** the master is a 64 GB unit, so the live capture is the
  whole 62 GB eMMC, which a 32 GB camera cannot take and which takes about an
  hour per camera to write and verify. From it, a minimum-size image was made
  on the PC: the same files, root partition shrunk to 12 GiB (3 GiB free),
  13.4 GB in all. `flash_emmc.sh` grows it into the rest of a 32 GB or 64 GB
  eMMC after the verify (rehearsed on a sparse 32 GB file: 28.6 GiB, clean).
  See `master-os-backup/README.md` ("Minimum-size images").
