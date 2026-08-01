# Linux kernel for e8372h-153

NOTE: kernel was tested only with 21.318.01.00.00 firmware version

## Building kernel

for build you need a very old gcc version (gcc 4.6), for simplicy, I use gcc from [android-ndk-r9d](https://dl.google.com/android/ndk/android-ndk-r9d-linux-x86_64.tar.bz2)

Download a tarball with toolchain, unpack to some place (in my example this place is /tmp/old_gcc) and export TARGET_TOOLS_PREFIX with path to bin/, then compile a kernel and wifi driver

```
wget https://dl.google.com/android/ndk/android-ndk-r9d-linux-x86_64.tar.bz2
bsdtar xf ./android-ndk-r9d-linux-x86_64.tar.bz2 -C /tmp/old_gcc

export TARGET_TOOLS_PREFIX=/tmp/old_gcc/android-ndk-r9d/toolchains/arm-linux-androideabi-4.6/prebuilt/linux-x86_64/bin/arm-linux-androideabi-
export ARCH=arm
rm -rf out
mkdir out
make O=out stock_defconfig
make O=out -j8
./drivers/wifi/rtl_drv/build_wifi.sh
```

result is
`./out/arch/arm/boot/zImage`
`./drivers/wifi/rtl_drv/out/wifi_rtl/driver/rtl8192es.ko` aka /system/bin/wifi_rtl/driver/rtl8192_mfg.ko
`./drivers/wifi/rtl_drv/out/wifi_rtl/driver/rtl8192es_mfg.ko` aka /system/bin/wifi_rtl/driver/rtl8192.ko

## How to use

### how to build boot.img

Firstly, you need get a stock boot.img (you can get it from firmware update, or extract from running system by dd; dont forget remove ptable header (first 128 bytes))
```
dd if=./mtd7_kernel.bin of=./boot.img bs=1 skip=128
```

Then unpack boot.img trought [unpackbootimg](https://github.com/anestisb/android-unpackbootimg)
```
unpackbootimg -i boot.img -o kernel
```

we need `./kernel/boot.img-ramdisk.gz` and `./kernel/boot.img-second`

unpack ramdisk
```
mkdir ramdisk
bsdtar xf ./kernel/boot.img-ramdisk.gz -C ./ramdisk
```

Also, we need reaplce `/system/bin/wifi_rtl` (and `/system/bin/wifi_init.sh`) (because your kernel not compatible with stock wifi driver .ko)

lets just make a `my` dir in ramdisk and place driver to it.

```
mkdir ./ramdisk/my
cp -r <path_to_unpacked_directory>/system/bin/wifi_rtl ./ramdisk/my
cp -r <path_to_unpacked_directory>/system/bin/wifi_init.sh ./ramdisk/my
```

replace stock .ko to ours
```
cp <kernel_dir>/drivers/wifi/rtl_drv/out/wifi_rtl/driver/rtl8192es.ko ./ramdisk/my/wifi_rtl/driver/rtl8192.ko
cp <kernel_dir>/drivers/wifi/rtl_drv/out/wifi_rtl/driver/rtl8192es_mfg.ko ./ramdisk/my/wifi_rtl/driver/rtl8192_mfg.ko
```

disable powersafe feature (our driver cant recover from powersafe mode)
for this add `iwpriv wlan0 stopps 1` before `exit 0` in `./ramdisk/my/wifi_rtl/exe/wifi_init.sh`

and in file `./ramdisk/init.rc` replace string `service init_wifi /system/bin/wifi_init.sh` to `service init_wifi /my/wifi_init.sh`

pack ramdisk
```
(cd ./ramdisk && find . | bsdcpio -o -H newc --owner 0:0 | gzip -9) > ./ramdisk.bin
```

and combine all to new boot.img

```
mkbootimg \
	--kernel <path_to_kernel>/out/arch/arm/boot/zImage \
	--ramdisk ./ramdisk.bin \
	--base 0x54c08000 \
	--cmdline "root=/dev/ram0 rw console=ttyAMA0,115200 console=uw_tty0,115200 rdinit=/init loglevel=5 mem=0x3300000" \
	--pagesize 2048 \
	--kernel_offset 0x00008000 \
	--ramdisk_offset 0x01000000 \
	--second_offset 0x00f00000 \
	--second kernel/boot.img-second \
	--tags_offset 0x00000100 \
	-o new_boot.img
```

### How to run

Flash [custom bootloader](https://github.com/hitechshell/balong-legacy-bootloader)

to `fastboot` partition (you can do this trough emergency mode using this bootloader)
NOTE: default behaviour of custom bootloader is provide fastboot, for easy debugging

After flashing and rebooting, you can use fastboot to interact with modem:

For run our new_boot.img image just run:
```
fastboot oem m3boot && fastboot boot new_boot.img
```
