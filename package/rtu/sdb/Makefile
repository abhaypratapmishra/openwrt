include $(TOPDIR)/rules.mk

PKG_NAME:=sdb
PKG_RELEASE:=1

PKG_SOURCE_PROTO:=git
PKG_SOURCE_URL:=git@github.com:abhaypratapmishra/students.git
PKG_SOURCE_DATE:=2026-12-04
PKG_SOURCE_VERSION:=3a6347208063bebf20b683f780607d45a9bff457
PKG_MIRROR_HASH:=skip

PKG_MAINTAINER:=Abhay Pratap Mishra

include $(INCLUDE_DIR)/package.mk

define Package/$(PKG_NAME)
  SECTION:=RTU
  CATEGORY:=RTU
  DEPENDS:=
  TITLE:=Simple student database app
endef

define Package/$(PKG_NAME)/install
	$(INSTALL_DIR) $(1)/bin
	$(CP) $(PKG_BUILD_DIR)/sdb $(1)/bin/
endef

$(eval $(call BuildPackage,$(PKG_NAME)))
