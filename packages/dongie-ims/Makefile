# SPDX-License-Identifier: GPL-2.0-only
#
# OpenWrt package Makefile for dongie-ims (userspace VoWiFi/VoLTE IMS daemon).
#
# Licensing note: this Makefile and OpenWrt packaging glue are GPL-2.0-only;
# dongie-ims itself is built as a standalone GPL-3.0-only binary (ims-go) with
# its own PKG_LICENSE, communicating only over a unix domain socket.

include $(TOPDIR)/rules.mk

PKG_NAME:=dongie-ims
PKG_VERSION:=0.4.0
PKG_RELEASE:=1

PKG_SOURCE:=$(PKG_NAME)-$(PKG_VERSION).tar.gz
PKG_SOURCE_URL:=https://codeload.github.com/derpyspike/dongie-ims/tar.gz/v$(PKG_VERSION)?
PKG_HASH:=fcdfc5759b55eeff3106b9f5f977c7e6d8a9e3d0cf6ca742ea334bc2d6ac6216

PKG_MAINTAINER:=Alejandro Martinez <zen@itram.es>
PKG_LICENSE:=GPL-3.0-only
PKG_LICENSE_FILES:=LICENSE

PKG_BUILD_DEPENDS:=golang/host
PKG_BUILD_PARALLEL:=1
PKG_BUILD_FLAGS:=no-mips16

GO_PKG:=dongie-ims

include $(INCLUDE_DIR)/package.mk
include $(TOPDIR)/feeds/packages/lang/golang/golang-package.mk

define Package/dongie-ims
  SECTION:=net
  CATEGORY:=Network
  SUBMENU:=Telephony
  TITLE:=Userspace VoWiFi/VoLTE IMS daemon for MSM8916 sticks
  URL:=https://github.com/derpyspike/dongie-ims
  DEPENDS:=@TARGET_msm89xx $(GO_ARCH_DEPENDS) +modemmanager +qmi-utils +ip-full +ca-bundle
endef

define Package/dongie-ims/description
 Userspace IMS daemon (VoWiFi over IKEv2/SWu and VoLTE over the DATA6_CNTL
 QMI channel / wwan1) built on github.com/damonto/ims-go. Intended for
 MSM8916 sticks whose modem firmware lacks native VoLTE support.
 Exposes a local unix-socket JSON API and WebRTC audio bridge.
 Do not enable alongside native modem IMS (ufi-voice / imsdcm) on the same SIM.
endef

define Package/dongie-ims/conffiles
/etc/config/dongie-ims
/etc/dongie-ims/
endef

define Build/Compile
	( \
		cd $(PKG_BUILD_DIR) && \
		$(GO_PKG_VARS) \
		sh ./scripts/vendor.sh && \
		$(GO_PKG_VARS) \
		CGO_ENABLED=0 \
		go build \
			-mod=vendor \
			-trimpath \
			-ldflags="-s -w -X main.version=$(PKG_VERSION)" \
			-o $(PKG_BUILD_DIR)/dongie-ims . \
	)
endef

define Package/dongie-ims/install
	$(INSTALL_DIR) $(1)/usr/sbin $(1)/etc/init.d $(1)/etc/config $(1)/etc/dongie-ims $(1)/usr/share/dongie-ims
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/dongie-ims $(1)/usr/sbin/dongie-ims
	$(INSTALL_BIN) ./files/dongie-ims.init $(1)/etc/init.d/dongie-ims
	$(INSTALL_CONF) ./files/dongie-ims.config $(1)/etc/config/dongie-ims
	$(INSTALL_DATA) $(PKG_BUILD_DIR)/carriers.json $(1)/usr/share/dongie-ims/carriers.json
endef

$(eval $(call BuildPackage,dongie-ims))
