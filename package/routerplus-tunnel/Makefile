include $(TOPDIR)/rules.mk

PKG_NAME:=routerplus-tunnel
PKG_RELEASE:=1
PKG_LICENSE:=GPL-2.0

include $(INCLUDE_DIR)/package.mk

define Package/routerplus-tunnel
  SECTION:=base
  CATEGORY:=Base system
  TITLE:=Router+ first-boot SSTP management tunnel
  PKGARCH:=all
  DEPENDS:=+sstp-client +kmod-mppe +ca-bundle
endef

define Package/routerplus-tunnel/description
 Brings the management tunnel up from the image's own defaults, so a router
 that was factory reset or upgraded comes back on its own: a uci-defaults
 hook writes the interface and its firewall zone on a fresh overlay, and a
 procd supervisor re-dials with backoff because netifd never retries a
 failed proto handler.
endef

define Build/Configure
endef

define Build/Compile
endef

define Package/routerplus-tunnel/install
	$(INSTALL_DIR) $(1)/etc/uci-defaults $(1)/etc/init.d $(1)/usr/sbin
	$(INSTALL_DIR) $(1)/etc/ppp/ip-up.d $(1)/etc/ppp/ip-down.d
	$(INSTALL_DIR) $(1)/lib/upgrade/keep.d
	$(INSTALL_BIN) ./files/etc/uci-defaults/95-routerplus-tunnel $(1)/etc/uci-defaults/95-routerplus-tunnel
	$(INSTALL_BIN) ./files/etc/init.d/routerplus-tunnel $(1)/etc/init.d/routerplus-tunnel
	$(INSTALL_BIN) ./files/usr/sbin/rp-tunnel-keepalive $(1)/usr/sbin/rp-tunnel-keepalive
	$(INSTALL_BIN) ./files/etc/ppp/ip-up.d/50-routerplus-tunnel $(1)/etc/ppp/ip-up.d/50-routerplus-tunnel
	$(INSTALL_BIN) ./files/etc/ppp/ip-down.d/50-routerplus-tunnel $(1)/etc/ppp/ip-down.d/50-routerplus-tunnel
	$(INSTALL_DATA) ./files/lib/upgrade/keep.d/routerplus-tunnel $(1)/lib/upgrade/keep.d/routerplus-tunnel
endef

$(eval $(call BuildPackage,routerplus-tunnel))
