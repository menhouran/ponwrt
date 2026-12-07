include $(TOPDIR)/rules.mk
include $(INCLUDE_DIR)/image.mk

AIROHA_USB_STORAGE_PACKAGES := \
  block-mount kmod-usb-storage kmod-usb-storage-uas \
  kmod-fs-ext4 kmod-fs-vfat kmod-fs-exfat

# The xHCI controllers are useless without a driver for what is plugged into
# them: a USB NIC (RTL8156 and friends speak CDC-NCM) needs usbnet on top of
# the host controller, which kmod-usb3 alone does not pull in.
AIROHA_USB_NET_PACKAGES := \
  kmod-usb-net kmod-usb-net-cdc-ether kmod-usb-net-cdc-ncm \
  kmod-usb-net-rtl8152 r8152-firmware usbutils

loadaddr-$(CONFIG_TARGET_airoha_an7581) := 0x80200000
loadaddr-$(CONFIG_TARGET_airoha_an7583) := 0x80200000
loadaddr-$(CONFIG_TARGET_airoha_en7523) := 0x80200000

# default all platform image(fit) build
define Device/Default
  PROFILES = Default $$(DEVICE_NAME)
  KERNEL_NAME := Image
  KERNEL = kernel-bin | lzma | \
	fit lzma $$(KDIR)/image-$$(firstword $$(DEVICE_DTS)).dtb
  KERNEL_INITRAMFS = kernel-bin | lzma | \
	fit lzma $$(KDIR)/image-$$(firstword $$(DEVICE_DTS)).dtb
  KERNEL_LOADADDR = $(loadaddr-y)
  FILESYSTEMS := squashfs
  DEVICE_DTS = $$(SOC)-$(lastword $(subst _, ,$(1)))
  DEVICE_DTS_DIR := ../dts
  IMAGES := sysupgrade.bin
  IMAGE/sysupgrade.bin := append-kernel | pad-to 128k | append-rootfs | \
	pad-rootfs | append-metadata
endef

include $(SUBTARGET).mk

define Image/Build
	$(call Image/Build/$(1),$(1))
endef

$(eval $(call BuildImage))
