# SPDX-License-Identifier: GPL-2.0-only
#
# Copyright (C) 2013-2021 OpenWrt.org

include $(TOPDIR)/rules.mk

PKG_NAME:=iot-relay
PKG_RELEASE:=1

PKG_BUILD_DIR := $(BUILD_DIR)/$(PKG_NAME)

include $(INCLUDE_DIR)/package.mk

define Package/iot-relay
  SECTION:=utils
  CATEGORY:=Base system
  DEPENDS:= \
	+@BUSYBOX_CONFIG_UDHCPD \
	+@BUSYBOX_CONFIG_INOTIFYD \
	+kmod-gpio-button-hotplug \
	+zram-swap +uci
  TITLE:=IOT Relay Scripts
  PKGARCH:=all
endef

define Package/iot-relay/description
 A set of scripts to access and control WiFi only IOT relay devices
 i.e. IOT plugs and wall switches
endef

define Build/Prepare
endef

define Build/Configure
endef

define Build/Compile
endef

define Package/iot-relay/install
	$(CP) ./files/* $(1)/
endef

define Package/iot-relay/postinst
#!/bin/sh
if [ -n "$${IPKG_INSTROOT}" ]; then
	mv -f "$${IPKG_INSTROOT}/usr/share/iot-relay/failsafe.button" "$${IPKG_INSTROOT}/etc/rc.button/failsafe"
	chmod 0755 "$${IPKG_INSTROOT}/etc/rc.button/failsafe"
fi
exit 0
endef

$(eval $(call BuildPackage,iot-relay))
