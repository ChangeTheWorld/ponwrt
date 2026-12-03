include $(TOPDIR)/rules.mk

PKG_NAME:=airoha-clankernpu
# APK version syntax does not accept the date's hyphen separators.
PKG_VERSION:=2026.09.29
PKG_RELEASE:=1

PKG_SOURCE_PROTO:=git
PKG_SOURCE_URL:=https://github.com/ClankerConstruction/ClankerNPU.git
PKG_SOURCE_DATE:=2026-09-29
PKG_SOURCE_VERSION:=735529c10d5120e10f7e4a6ddf97fb384fce9903
PKG_SOURCE_SUBDIR:=$(PKG_NAME)-$(PKG_VERSION)
PKG_SOURCE:=$(PKG_NAME)-$(PKG_VERSION).tar.gz

PKG_BUILD_DIR:=$(BUILD_DIR)/$(PKG_NAME)-$(PKG_VERSION)

include $(INCLUDE_DIR)/package.mk

RISCV_PREFIX?=riscv64-unknown-elf-

define Package/airoha-en7581-clankernpu-nowifi
  SECTION:=firmware
  CATEGORY:=Firmware
  TITLE:=ClankerNPU firmware for Airoha AN7581 (no Wi-Fi)
  URL:=https://github.com/ClankerConstruction/ClankerNPU
endef

define Package/airoha-en7581-clankernpu-nowifi/description
  Locally built AN7581 NPU firmware with PPE/HWNAT and tunnel offload.
  Wi-Fi offload is disabled. Source is fetched at a pinned upstream commit.
endef

# When the workflow has restored the separately published NPU binaries,
# reuse them instead of invoking the RISC-V build. If either file is absent,
# fall back to the normal source build.
define Build/Compile
	if [ -n "$(NPU_PREBUILT_DIR)" ] && \
	   [ -s "$(NPU_PREBUILT_DIR)/an7581_npu_rv32.bin" ] && \
	   [ -s "$(NPU_PREBUILT_DIR)/an7581_npu_data.bin" ]; then \
		echo "Using saved AN7581 ClankerNPU binaries"; \
		mkdir -p "$(PKG_BUILD_DIR)/build/AN7581_NOWIFI"; \
		cp "$(NPU_PREBUILT_DIR)/an7581_npu_rv32.bin" "$(PKG_BUILD_DIR)/build/AN7581_NOWIFI/npu_rv32.bin"; \
		cp "$(NPU_PREBUILT_DIR)/an7581_npu_data.bin" "$(PKG_BUILD_DIR)/build/AN7581_NOWIFI/npu_data.bin"; \
	else \
		command -v $(RISCV_PREFIX)gcc >/dev/null 2>&1 || { \
			echo "ERROR: $(RISCV_PREFIX)gcc is required (GCC 14.2 recommended)."; \
			echo "Install a riscv64-unknown-elf toolchain or set RISCV_PREFIX."; \
			exit 1; \
		}; \
		$(MAKE) -C $(PKG_BUILD_DIR) \
			SOC=AN7581 WIFI=NOWIFI \
			CROSS="$(RISCV_PREFIX)" \
			GITREV="$(PKG_SOURCE_VERSION)"; \
	fi
endef

define Package/airoha-en7581-clankernpu-nowifi/install
	$(INSTALL_DIR) $(1)/lib/firmware/airoha
	$(INSTALL_DATA) \
		$(PKG_BUILD_DIR)/build/AN7581_NOWIFI/npu_rv32.bin \
		$(1)/lib/firmware/airoha/an7581_npu_rv32.bin
	$(INSTALL_DATA) \
		$(PKG_BUILD_DIR)/build/AN7581_NOWIFI/npu_data.bin \
		$(1)/lib/firmware/airoha/an7581_npu_data.bin
endef

$(eval $(call BuildPackage,airoha-en7581-clankernpu-nowifi))
