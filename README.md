# How to flip the Google Glass display 180°

You can turn the whole Google Glass Explorer Edition interface upside down by replacing one system file over ADB. A second file reverses the touchpad to match, so swipes don't feel backwards.

**Download the display file for your version:**

| Glass version | Build | Patched file | MD5 | Tested on a Glass |
| --- | --- | --- | --- | --- |
| XE23 | XRH19 | [android.policy.180.odex](../../raw/main/android.policy.180.odex) | `0f0141b9a080aa08fffcc21e1f2385d8` | Yes |
| XE24 | XRH35 | [android.policy.180.xe24.odex](../../raw/main/android.policy.180.xe24.odex) | `dab24d8e3df2a19b07488bf8daa18548` | Not yet |

**Download the touchpad file (same for both versions):**

| Patched file | MD5 | Tested on a Glass |
| --- | --- | --- |
| [libinputservice.180.so](../../raw/main/libinputservice.180.so) | `1ea0dcf758adbde05e39efa3516e3de2` | XE23 yes, XE24 not yet |

## Before you start

- **Build XRH19 (XE23) or XRH35 (XE24) only.** Check with `adb shell getprop ro.build.display.id`.
- **Root over ADB.** Run `adb root`, then `adb shell id`. You need to see `uid=0(root)`. The stock XE24 boot image has root turned off, so you need a rooted one.
- **A backup.** Copy your photos and videos off Glass first.

> [!WARNING]
> Use only the display file for your build. Glass needs these files to start. A bad or mismatched copy can leave it stuck while booting, so check every checksum and keep the original.

## Get the display file

Download the display file for your build from the table above, or make your own with the steps below.

<details>
<summary>Patch your own copy</summary>

Pull your own copy:

```
adb pull /system/framework/android.policy.odex
```

Check its MD5 against the "Original" row for your build. If it doesn't match, stop, because these offsets won't fit your file.

Make a copy named `android.policy.180.odex` (XE23) or `android.policy.180.xe24.odex` (XE24), and change four bytes in a hex editor:

| Offset | XE23 | XE24 | What it is |
| --- | --- | --- | --- |
| `0x1E1E5` | `00` to `20` | `00` to `20` | Rotation: 0 becomes 2 |
| `0x30` | `0C` to `2C` | `18` to `38` | Checksum |
| `0x32` | `3D` to `74` | `D2` to `09` | Checksum |
| `0x33` | `BE` to `80` | `4C` to `0F` | Checksum |

| MD5 | XE23 | XE24 |
| --- | --- | --- |
| Original | `ae3dbec2d5988b16cc1305590bdc7aff` | `7fdd38343b53af3792c69278b2bd292e` |
| Patched | `0f0141b9a080aa08fffcc21e1f2385d8` | `dab24d8e3df2a19b07488bf8daa18548` |

</details>

## Push the display file to Glass

Copy it over under a temporary name, so nothing is replaced yet. Run only the push command for your version.

XE23:

```
adb remount
adb push android.policy.180.odex /system/framework/android.policy.odex.new
```

XE24:

```
adb remount
adb push android.policy.180.xe24.odex /system/framework/android.policy.odex.new
```

Then, on either version:

```
adb shell chmod 644 /system/framework/android.policy.odex.new
adb shell chown root.root /system/framework/android.policy.odex.new
adb shell "md5 /system/framework/android.policy.odex /system/framework/android.policy.odex.new"
```

Continue only if both checksums match your version:

| File | XE23 | XE24 |
| --- | --- | --- |
| `android.policy.odex` (original) | `ae3dbec2d5988b16cc1305590bdc7aff` | `7fdd38343b53af3792c69278b2bd292e` |
| `android.policy.odex.new` (patched) | `0f0141b9a080aa08fffcc21e1f2385d8` | `dab24d8e3df2a19b07488bf8daa18548` |

## Swap and reboot

This keeps the original on Glass as `android.policy.odex.orig`:

```
adb shell "cd /system/framework && mv android.policy.odex android.policy.odex.orig && mv android.policy.odex.new android.policy.odex && sync"
adb shell "ls -l /system/framework/android.policy.odex*"
```

Check that both `android.policy.odex` and `android.policy.odex.orig` are listed, then reboot:

```
adb reboot
```

When Glass comes back up, the display should be upside down.

## Flip the touchpad to match

After the display is flipped, swipes feel backwards because Glass always reads the touchpad at 0°. This file makes it read at 180°, which reverses up/down and left/right for the whole system. The original library is identical on XE23 and XE24.

Copy it over under a temporary name:

```
adb remount
adb push libinputservice.180.so /system/lib/libinputservice.so.new
adb shell chmod 644 /system/lib/libinputservice.so.new
adb shell chown root.root /system/lib/libinputservice.so.new
adb shell "md5 /system/lib/libinputservice.so /system/lib/libinputservice.so.new"
```

Continue only if both checksums match:

| File | MD5 |
| --- | --- |
| `libinputservice.so` (original) | `9e001384beb41f32ad8341488dcfd749` |
| `libinputservice.so.new` (patched) | `1ea0dcf758adbde05e39efa3516e3de2` |

Swap it in, keeping the original as `libinputservice.so.orig`:

```
adb shell "cd /system/lib && mv libinputservice.so libinputservice.so.orig && mv libinputservice.so.new libinputservice.so && sync"
adb shell "ls -l /system/lib/libinputservice.so*"
```

Check that both `libinputservice.so` and `libinputservice.so.orig` are listed, then reboot:

```
adb reboot
```

To confirm it worked, run this and look for `SurfaceOrientation: 2`:

```
adb shell "dumpsys input | grep SurfaceOrientation"
```

<details>
<summary>Patch your own copy</summary>

Pull `/system/lib/libinputservice.so`, check that its MD5 matches the original above, and change these bytes in a hex editor:

| Offset | From | To |
| --- | --- | --- |
| `0x2F02E` | `B5 60` | `26 C6` |
| `0x2F030` | `31 60` | `35 60` |
| `0x2F032` | `72 60` | `02 25` |
| `0x2F034` | `F5 60` | `75 60` |
| `0x2F036` | `35 61` | `00 BF` |

The finished file's MD5 should be `1ea0dcf758adbde05e39efa3516e3de2`.

</details>

## Undo it

### Display

Put the original back and reboot:

```
adb wait-for-device
adb remount
adb shell "cd /system/framework && mv android.policy.odex.orig android.policy.odex && sync"
adb reboot
```

### Touchpad

```
adb wait-for-device
adb remount
adb shell "cd /system/lib && mv libinputservice.so.orig libinputservice.so && sync"
adb reboot
```

If Glass gets stuck while booting, try the same commands. ADB can often still connect at that point, but I haven't had to test that.
