include $(ROOTDIR)/rules.mk

PKG_NAME:=smartdns
PKG_VERSION:=48.5

PKG_SOURCE_PROTO:=git
PKG_SOURCE_URL:=https://www.github.com/pymumu/smartdns.git
PKG_SOURCE_VERSION:=2cfe33407d6effb547759c97b775940f0407ff96

include $(INCLUDE_DIR)/package.mk

$(eval $(call BuildPackage,smartdns))

LIBATOMIC:=$(shell readlink -f $$($(CC) $(CFLAGS) -print-file-name=libatomic.so.1))
romfs:
	$(ROMFSINST) -p +x $(LIBATOMIC) /lib/libatomic.so.1
	$(INSTALL_DIR) $(ROMFSDIR)/usr/bin
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/src/smartdns $(ROMFSDIR)/usr/bin/smartdns
	$(INSTALL_BIN) ./smartdns.sh $(ROMFSDIR)/usr/bin/smartdns.sh
	$(INSTALL_DIR) $(ROMFSDIR)/etc_ro
	$(INSTALL_DATA) ./conf/*.conf $(ROMFSDIR)/etc_ro/
