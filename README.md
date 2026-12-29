# How to flip the Google Glass display 180°

You can turn the whole Google Glass Explorer Edition interface upside down by replacing one system file over ADB.

**[Download the patched file: android.policy.180.odex](../../raw/main/android.policy.180.odex)** (build XRH19 only)

MD5: `0f0141b9a080aa08fffcc21e1f2385d8`

## Before you start

- **Build XRH19 (XE23, Android 4.4.4) only.** Check with `adb shell getprop ro.build.display.id`.
- **Root over ADB.** Run `adb root`, then `adb shell id`. You need to see `uid=0(root)`.
- **A backup.** Copy your photos and videos off Glass first.

> [!WARNING]
> Glass needs this file to start. A bad copy can leave it stuck while booting, so check every checksum and keep the original.

## Get the patched file

Download [android.policy.180.odex](../../raw/main/android.policy.180.odex) from this repo, or make your own with the steps below.

<details>
<summary>Patch your own copy</summary>

Pull your own copy:

```
adb pull /system/framework/android.policy.odex
```

Its MD5 must be `ae3dbec2d5988b16cc1305590bdc7aff`. If it isn't, stop, because these offsets won't fit your file.

Make a copy named `android.policy.180.odex` and change four bytes in a hex editor:

| Offset | From | To | What it is |
| --- | --- | --- | --- |
| `0x1E1E5` | `00` | `20` | Rotation: 0 becomes 2 |
| `0x30` | `0C` | `2C` | Checksum |
| `0x32` | `3D` | `74` | Checksum |
| `0x33` | `BE` | `80` | Checksum |

The finished file's MD5 should be `0f0141b9a080aa08fffcc21e1f2385d8`.

</details>

## Push it to Glass

Copy it over under a temporary name, so nothing is replaced yet:

```
adb remount
adb push android.policy.180.odex /system/framework/android.policy.odex.new
adb shell chmod 644 /system/framework/android.policy.odex.new
adb shell chown root.root /system/framework/android.policy.odex.new
adb shell "md5 /system/framework/android.policy.odex /system/framework/android.policy.odex.new"
```

Continue only if both checksums match:

| File | MD5 |
| --- | --- |
| `android.policy.odex` (original) | `ae3dbec2d5988b16cc1305590bdc7aff` |
| `android.policy.odex.new` (patched) | `0f0141b9a080aa08fffcc21e1f2385d8` |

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

## Undo it

Put the original back and reboot:

```
adb wait-for-device
adb remount
adb shell "cd /system/framework && mv android.policy.odex.orig android.policy.odex && sync"
adb reboot
```

If Glass gets stuck while booting, try the same commands. ADB can often still connect at that point, but I haven't had to test that.
