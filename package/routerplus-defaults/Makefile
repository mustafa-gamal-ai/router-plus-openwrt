include $(TOPDIR)/rules.mk

PKG_NAME:=routerplus-defaults
PKG_RELEASE:=1
PKG_LICENSE:=GPL-2.0

include $(INCLUDE_DIR)/package.mk

define Package/routerplus-defaults
  SECTION:=base
  CATEGORY:=Base system
  TITLE:=Router+ field defaults (LAN, hostname, timezone, wireless)
  PKGARCH:=all
endef

define Package/routerplus-defaults/description
 The settings the v2 provisioning script used to set on every router, now
 applied from the image's own defaults on a fresh overlay: LAN at
 192.168.182.1 (the ISP modem is usually on 192.168.1.1), the Router-Plus
 hostname, the Cairo timezone, the Router+ banner, and on the wireless side
 one Router Plus SSID, country EG, radios on and disassoc_low_ack. Every
 value is written only where it is still the stock default.
endef

define Build/Configure
endef

define Build/Compile
endef

define Package/routerplus-defaults/install
	$(INSTALL_DIR) $(1)/etc/uci-defaults $(1)/etc/init.d
	$(INSTALL_BIN) ./files/etc/uci-defaults/96-routerplus-defaults $(1)/etc/uci-defaults/96-routerplus-defaults
	$(INSTALL_BIN) ./files/etc/init.d/routerplus-defaults $(1)/etc/init.d/routerplus-defaults
endef

$(eval $(call BuildPackage,routerplus-defaults))
