---
layout: post
title: "MüesliOS: from a boot image to a browser"
---

I am continuing my experiments with a Genode-based OS for smartphones. The
main goal of this iteration was to make it possible to install apps and
configure the system on the phone itself, and to have at least a working
browser.

## What is new

- device bootstrapping
- a management system
- experimental VMM support and a browser port

## Device bootstrapping

A smartphone is not a general-purpose computer, so it is not easy to
change basic things like the disk partitions. I decided to keep the
existing Pixel partitions: MüesliOS uses only `boot`, `init_boot` and the
data partition. The idea is that the user flashes a boot image with the
base part of MüesliOS, and then uses the management system to install the
other components, similar to Sculpt OS. Right now my setup is a dual boot
with a modified LineageOS: the MüesliOS storage is a pinned file on
Android's data partition, but the whole data partition can be used as
well.

The boot image includes only the components needed for bootstrapping:

- the kernel (base-hw) and Sculpt's static init with the depot tools
- the drivers: platform, display, touchscreen, keys, GPU, UFS storage, USB
  gadget, Wi-Fi and the real-time clock
- the storage stack: partitions, the store file on the data partition,
  ext4 and `mke2fs`
- adb over USB, the management system and a minimal GUI with the lock
  screen

After the minimal system boots, the user starts the setup over adb. I
chose adb because it doesn't need any additional tools on the host
machine. The management system also prepares the proprietary blobs
(firmware, modem files) from the device itself and the original Pixel OS
image.

## Management system

The naming continues the muesli theme, and the components are: Chacheli
(Swiss German for a small bowl) and Löffeli (a little spoon). The motto is
"build your own muesli" from small components.

Chacheli is the service that does all the management work, the role that
Sculpt's manager plays in Sculpt. Löffeli (`lf` on the command line) is
its CLI frontend.

The benefit of this split is that a UI can be added later on top of the
same interface. For example, the new Settings app and the `lf wifi` /
`lf data` commands both control Wi-Fi and mobile data through Chacheli.

I am trying to follow the ideas of Sculpt's Leitzentrale about system
configuration, but because of the smartphone form factor I want to
simplify the configuration by automating it, e.g. routes to services are
set up automatically. Of course, the user can still edit the configuration
files manually.

## New components

Many new components were added:

- the management system (Chacheli and Löffeli) and adb
- the Settings app with Wi-Fi and mobile data. The
  [first demo]({{ site.baseurl }}{% post_url 2026-11-14-calls-and-sms %})
  had only calls and SMS. Wi-Fi and mobile data worked just in their own
  tests. Now they are part of the system, which uses Wi-Fi when it is
  available and mobile data otherwise
- performance: `cpu_placer`, which balances threads between the CPU cores,
  sets the CPU clocks and boosts latency-bound threads
- `lx_ext4`: Linux's ext4 ported with the DDE Linux approach. The whole
  system uses it for its ext4 volumes: the store, persist and the modem
  firmware
- a fork of Genode's VMM
  ([source](https://codeberg.org/genodelabs/genode/src/branch/main/repos/os/src/server/vmm))
  with virgl support, to run Waydroid. The Linux guest of the Waydroid VM
  runs with 3D acceleration (virgl), sound and multi-touch input. The
  base-hw kernel needed some work for it too, e.g. handling a guest's WFI
  in the kernel and 40-bit physical addresses
- an experimental port of the [Ladybird](https://ladybird.org) browser
  with a lightweight UI on LVGL
  ([source](https://github.com/iloskutov/goa-packages/tree/main/ladybird))

## Open items

The performance of the system is still not good. I expected a
four-year-old flagship device to be more usable. There is a lot of room
for improvement. Some of my experiments changed original Genode interfaces
and ideas. I am still experimenting and will revisit them later. However,
a phone may need different approaches than a more generic desktop OS.

Power management is very important on a mobile phone, and it has to be
considered in the whole OS design, from the kernel and drivers up to the
application life cycle.

Memory usage of the OS and apps also needs more tuning. Currently, with
8 GB of RAM I cannot even run the browser and the Waydroid VM in parallel.
This can partly be solved with more precise RAM quotas and by optimizing
the code.

## Setup walkthrough

The depot with the MüesliOS packages is not public yet. For now you build
it and serve it from your PC in the local network. The depot of the first
demo is not updated any more because of GitHub's limits on file sizes, and
it will be replaced.

You need the same phone setup as for the first demo: a Pixel 7 with
[unlocked boot loader](https://github.com/iloskutov/genode-pixel/blob/main/doc/device_preparation.md)
and Android with `adb root` (e.g. LineageOS). The storage of MüesliOS is a
pinned reservation file in Android's data partition. My patched LineageOS
creates this file, but it is not published yet.

### Build on the PC

All sources are on GitHub. The Genode tree goes into `genode-pub`, because
goa-packages expects it there. The packages are built with my fork of
[Goa](https://github.com/iloskutov/goa).

```sh
mkdir ~/mueslios && cd ~/mueslios
git clone -b pixel7 https://github.com/iloskutov/genode.git genode-pub
git clone https://github.com/iloskutov/genode-pixel.git  genode-pub/repos/pixel
git clone https://github.com/iloskutov/genode-muesli.git genode-pub/repos/muesli
git clone https://github.com/iloskutov/goa-packages.git
git clone https://github.com/iloskutov/goa.git
export PATH=~/mueslios/goa/bin:$PATH
echo "lappend allowed_paths $HOME/mueslios/genode-pub" >> ~/goarc
```

You also need the Genode tool chain 25.05. Set up the build directory with
`tool/create_builddir arm_v8a` and `etc/build.conf` as in the first post.
If ports are missing, the build prints the `prepare_port` command for
them. Ladybird has a long build and needs some host tools (clang, cmake,
ninja and Rust 1.98.0 with `rust-src`), see
[ladybird/README](https://github.com/iloskutov/goa-packages/blob/main/ladybird/README).

```sh
cd ~/mueslios/genode-pub
BOARD=google_pixel7 repos/muesli/tool/mueslios_depot fetch
cd ~/mueslios/goa-packages
for p in faenschterli telephony telephony_modem phone messages contacts \
         glmark2_26 mesa26_gpu-softpipe mesa26_gpu-panfrost \
         android-launcher/modem_stack vm_launcher vmm; do
    goa export -C $p --depot-overwrite
done
# Ladybird: its libraries first, in the order of ladybird/README
cd ~/mueslios/genode-pub
BOARD=google_pixel7 repos/muesli/tool/mueslios_depot build
SERVE_BIND=0.0.0.0 repos/muesli/tool/mueslios_depot serve
make -C build/arm_v8a run/mueslios_pixel KERNEL=hw BOARD=google_pixel7
```

### First boot

```sh
cd ~/mueslios/genode-pub
adb reboot bootloader
fastboot boot build/arm_v8a/var/run/mueslios_pixel.img
export ANDROID_SERIAL=G-genode
adb shell lf status
```

`fastboot boot` doesn't flash anything, so a restart brings Android back.
The commands below run in `~/mueslios/genode-pub`.

### Storage, blobs and settings

The firmware comes from Google's factory image of the Pixel 7, version
CP3A.261005.002.A1. Download it from
[Google's site](https://developers.google.com/android/images#panther)
(`panther-cp3a.261005.002.a1-factory-857f0cec.zip`). The proprietary
bundle is made from it on the PC.

```sh
adb shell lf partitions format store --yes
adb shell lf partitions use store

tool/ports/prepare_port mali_firmware
repos/muesli/tool/proprietary_bundle build <path>/panther-cp3a.261005.002.a1-factory-857f0cec.zip \
    --out pixel7.mpb
adb push pixel7.mpb /data/
adb shell lf proprietary import /data/pixel7.mpb --yes
adb shell lf phone_data import --yes
```

`lf phone_data import` copies the data of this phone that the modem needs
from its own partitions.

The PIN of the lock screen needs `-t`, otherwise `lf` shows no prompt and
the PIN is echoed:

```sh
adb shell -t lf lock pin
```

```sh
adb shell lf wifi on
adb shell lf wifi scan
adb shell lf wifi connect <ssid> <passphrase>
```

### Packages

```sh
adb push build/arm_v8a/var/mueslios_depot/mueslitest.pubkey /data/
adb shell lf depot add iloskutov_pixel7 http://<pc-ip>:8580 --pubkey /data/mueslitest.pubkey
adb shell lf depot add genodelabs http://<pc-ip>:8580 --pubkey /data/mueslitest.pubkey
adb shell lf depot sync iloskutov_pixel7

adb shell lf depot install iloskutov_pixel7/pkg/faenschterli --yes
for p in phone messages contacts mesa26_gpu-panfrost glmark2_26 ladybird \
         telephony_modem; do
    adb shell lf depot install iloskutov_pixel7/pkg/$p
done
adb shell lf depot install iloskutov_pixel7/pkg/modem_stack --yes
adb shell lf configs save
```

The shell (Fänschterli) goes first, and only once: the apps connect their
GUI to the shell when they are installed. As in Sculpt, nothing is saved
automatically. `lf configs save` keeps the configuration on the store.

### Waydroid

The guest's Linux kernel and rootfs are built with Yocto. This layer will
be published later too, but in theory any rootfs that starts Waydroid
automatically can be used. The Android image is Waydroid's `arm64_only`
build:
[system](https://sourceforge.net/projects/waydroid/files/images/system/lineage/waydroid_arm64_only/lineage-20.0-20260927-VANILLA-waydroid_arm64_only-system.zip/download)
and
[vendor](https://sourceforge.net/projects/waydroid/files/images/vendor/waydroid_arm64_only/lineage-20.0-20261022-MAINLINE-waydroid_arm64_only-vendor.zip/download).
Both go into one ext4 image:

```sh
mkdir android
unzip lineage-20.0-20260927-VANILLA-waydroid_arm64_only-system.zip -d android
unzip lineage-20.0-20261022-MAINLINE-waydroid_arm64_only-vendor.zip -d android
mkfs.ext4 -L android -d android android.img 2G
```

```sh
adb shell lf depot install iloskutov_pixel7/pkg/vmm --name waydroid --title Waydroid \
    --ram 2800M --route fs:vm=default_fs_rw:/vms/waydroid --route gpu=panthor_gpu --yes
```

The install makes the VM's directory `/data/vms/waydroid`. Save this
description of the VM as the file `vm`:

```
vm | ram: 2G | cpus: 4 | first_cpu: 4
+ kernel  | file: Image
+ cmdline | value: root=/dev/vda ro console=ttyAMA0
+ disk vda | file: rootfs.ext4
+ disk vdb | file: android.img
+ disk vdc | file: data.img | writeable: yes
+ net eth0
+ gpu gpu0 | virgl: yes | width: 1080 | height: 2218
+ input input0 | touch: yes | width: 1080 | height: 2218
+ rtc
```

`data.img` is an empty ext4 image, Android's `/data`. `D` is the deploy
directory of the Yocto build. Push `vm` last, a changed description
restarts the VM:

```sh
D=<yocto build>/tmp/deploy/images/waydroid-vm-arm64
mkfs.ext4 -q -F data.img 8G
adb push $D/Image /data/vms/waydroid/Image
adb push $D/waydroid-vm-image-waydroid-vm-arm64.rootfs.ext4 /data/vms/waydroid/rootfs.ext4
adb push android.img /data/vms/waydroid/android.img
adb push data.img /data/vms/waydroid/data.img
adb push vm /data/vms/waydroid/vm
adb shell lf configs save
```

The first start of Waydroid from the launcher takes a few minutes.

### Reboot

```sh
adb reboot bootloader
fastboot boot build/arm_v8a/var/run/mueslios_pixel.img
```

Everything installed stays on the store.

<video src="{{ '/assets/video/boot-image-to-browser-2026-12-05.mp4' | relative_url }}"
       poster="{{ '/assets/video/boot-image-to-browser-2026-12-05.jpg' | relative_url }}"
       controls muted playsinline width="328"></video>
