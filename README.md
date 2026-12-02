# Broadcom ControlVault 3 fingerprint fix (Dell 0a5c:5843)

Applied 2026-12-02 on this machine. Hardware: Broadcom BCM58200 ControlVault 3
(Citadel A0 CID7, Goodix GF5288 sensor), driver `libfprint-2-tod1-broadcom`
5.15.021.0, fprintd 1.94.5, Omarchy 4.5.0.

Repository: https://github.com/vitally/dell-controlvault-fingerprint-fix

Layout:
- `broadcom-host-event-shim/` — shim source (from the upstream toolkit linked below)
- `libfprint-tod/` — PKGBUILD, patch, and the original + patched packages
- `systemd/`, `pam/` — copies of the installed service and PAM configs
- `controlvault-toolkit/` — local, gitignored clone of the upstream toolkit

## What was wrong

1. The proprietary Broadcom Linux blob never answers the ControlVault
   host-timestamp interrupt (interrupt type 5 on endpoint 0x85). Enrollment
   therefore hangs at the final commit and fails with
   `Enrollment failed : Device status = (11)`.
2. libfprint's software thermal model (not a real temperature sensor) disables
   the device after ~180 s of continuous activity. Because the vendor TOD
   driver leaves `temp_hot_seconds` at 0, the default 3 min / 9 min model was
   applied. This produced `Device disabled to prevent overheating`.

No Windows install, fingerprint-data erase, or firmware flashing is needed.

## Installed changes

1. `fprintd` unmasked.
2. Host-timestamp shim:
   - `/usr/local/lib/libbcm-cv-host-event-shim.so`
   - `/etc/systemd/system/fprintd.service.d/override.conf`
   Source: https://github.com/GrecAndrei/controlvault-fingerprint-passkey-toolkit
   (`broadcom-host-event-shim/`)
3. Patched `libfprint-tod` package `1.95.2+tod1-2` built locally from the
   upstream `v1.95.2+tod1` tag plus
   `0001-tod-treat-legacy-drivers-as-always-on.patch`. The patch makes legacy
   TOD drivers (temp_hot_seconds == 0) always-on instead of applying the
   default thermal model.

## Fingerprint authentication

Enabled 2026-12-02 using Omarchy's own helpers, without re-enrolling:

- sudo: `/etc/pam.d/sudo` — clamshell gate + `auth sufficient pam_fprintd.so`
- polkit: `/etc/pam.d/polkit-1` — clamshell gate + `pam_fprintd.so`
- Lock screen: `/etc/pam.d/omarchy-lock-fingerprint` — `auth required
  pam_fprintd.so`, created by `omarchy-apply-lock`, together with
  `/usr/lib/systemd/system-sleep/fprintd-resume` and the 3 s stop-timeout
  drop-in.
- `omarchy-shell` was restarted so the lock plugin probes the new PAM file;
  `omarchy-shell lock status` reports `"fingerprint": true`.

The clamshell gate (`/usr/bin/omarchy-hw-laptop-closed`) skips fingerprint and
falls back to the password prompt when the lid is shut.

Login screen (SDDM) fingerprint is **not** enabled: Omarchy's setup covers
sudo, polkit, and the lock screen only. Password auth remains available
everywhere.

## Verification

- Enrollment: 10/10 stages, `commit enrollment returned status=0 (0x0)`,
  `Enrollment was successful!`
- Verify: `verify-match`, `identify returned status=0 (0x0), templates=1, result=1`
- Journal: `Not updating temperature model, device can run continuously!`
- No `Device status = (11)` and no overheating errors.
- sudo: `sudo -v` → `verify-match`, exit 0, no password (15:24:42).
- polkit: `pkexec` authentication for `omarchy-apply-lock` → `verify-match`
  (15:18:18).
- Lock screen: locked at 15:24:57, `omarchy-lock-fingerprint` prompted for
  the finger, `Authenticated successfully` and unlocked at 15:25:00.

## Rollback

Remove the shim and restore the stock library:

```sh
pkexec rm -f /etc/systemd/system/fprintd.service.d/override.conf \
             /etc/systemd/system/fprintd.service.d/no-timeout.conf \
             /usr/local/lib/libbcm-cv-host-event-shim.so
pkexec systemctl daemon-reload
pkexec systemctl restart fprintd

pkexec pacman -U "$HOME/Code/fingerprint-fix/libfprint-tod/libfprint-tod-1.95.2+tod1-1-x86_64.pkg.tar.zst"
```

To disable fingerprint authentication entirely:

```sh
pkexec systemctl mask fprintd.service
pkexec rm -f /etc/pam.d/omarchy-lock-fingerprint \
             /usr/lib/systemd/system-sleep/fprintd-resume \
             /etc/systemd/system/fprintd.service.d/10-stop-timeout.conf
pkexec sed -i '/pam_fprintd\.so/d;/omarchy-hw-laptop-closed/d' \
             /etc/pam.d/sudo /etc/pam.d/polkit-1
```

Restart the shell afterwards (`omarchy restart shell`) so the lock plugin
stops probing for the removed fingerprint PAM service. The lock screen then
uses its password PAM service only.

## Rebuild the patched library after an update

If an Omarchy/AUR update replaces `libfprint-tod` (a newer version than
`1.95.2+tod1-2`), the thermal guard can return. Rebuild from the files here:

```sh
cd "$HOME/Code/fingerprint-fix/libfprint-tod"
makepkg -f --skippgpcheck
pkexec pacman -U libfprint-tod-1.95.2+tod1-2-x86_64.pkg.tar.zst
```

## Notes

- The shim runs only inside `fprintd` (LD_PRELOAD) and only answers the
  host-timestamp event; it does not read or store biometric data.
- Password authentication is untouched.
- Omarchy 4.5.0's lock plugin already pauses fingerprint after the screen
  blanks and backs off on errors; combined with the thermal patch, the
  long-lock overheating loop is covered.
