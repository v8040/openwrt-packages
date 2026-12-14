# OpenWrt 21.02 package archive sources

All package contents are extracted from the pinned commits below

| Directory | Upstream repository | Commit | Version | Notes |
| --- | --- | --- | --- | --- |
| `luci-theme-argon` | https://github.com/jerrykuku/luci-theme-argon | `5b2e62b3cb34c5f02fd8b7f8872ceaf6eeef0c24` | 2.4.2 | Lua template theme, uses curl and jsonfilter |
| `luci-app-argon-config` | https://github.com/jerrykuku/luci-app-argon-config | `9bafffa885135fc78fb4c0106196f98d91d4dae7` | 1.0-r20261008 | No login_style or branding features, matches theme 2.4.2 |
| `luci-app-onliner` | https://github.com/kiddin9/op-packages | `0acff03804d77cbcf6b52e769d46d8a978ab9cf1` | 1.2 | Original author repo only has 1.1-5, older than 1.2 |
| `luci-app-pushbot` | https://github.com/zzsj0928/luci-app-pushbot | `1aaffd49fa971c90ebd5bd897e4888988b0004bd` | 5.09-r4 | Last Lua commit before pure ucode 5.10 |
| `luci-app-control-timewol` | https://github.com/Lienol/openwrt-package | `5e9236522cfb990662d2373556486a5d31227598` | 1.1-r2 | Lua CBI package, needs luci-compat |
| `luci-app-ddns-go` | https://github.com/immortalwrt/luci | `35309b1e55f6aa438295df32b15604bb28232caa` | openwrt-21.02 snapshot | Package path `applications/luci-app-ddns-go` |
| `ddns-go` | https://github.com/immortalwrt/packages | `91a15cd06849891139ca2c42ac446cc76e3e31b2` | 5.6.1 | Package path `net/ddns-go` |
| `luci-app-smartdns` | https://github.com/pymumu/luci-app-smartdns | `2f3549586f4f30337bea846d57304aaa046bb6d6` | 1.2025.47.2-r2 | No smartdns-ui dependency or menuconfig option |
| `smartdns` | https://github.com/pymumu/openwrt-smartdns | `47bb0f9b0997830f85c4a1d22c759e738b549724` | 1.2025.46.2-r3 | Last commit before unconditional rust include, smartdns-ui and rust build removed |
| `luci-app-zerotier` | https://github.com/immortalwrt/luci | `d2afa60ef40155022199a62fbd8e6713a7975c9c` | master snapshot | Package path `applications/luci-app-zerotier` |
| `zerotier` | https://github.com/openwrt/packages | `d1b5a6d68f2a17b73f5136d365bd1742a2dcac66` | 1.14.1-r3 | Package path `net/zerotier` |

## Local adjustments

Only the following Makefile changes were made for this repository layout and OpenWrt 21.02 compatibility

- `luci-app-ddns-go/Makefile`: `../../luci.mk` changed to `$(TOPDIR)/feeds/luci/luci.mk`
- `luci-app-smartdns/Makefile`: `../../luci.mk` changed to `$(TOPDIR)/feeds/luci/luci.mk`
- `luci-app-zerotier/Makefile`: `../../luci.mk` changed to `$(TOPDIR)/feeds/luci/luci.mk`
- `ddns-go/Makefile`: `../../lang/golang/golang-package.mk` changed to `$(TOPDIR)/feeds/packages/lang/golang/golang-package.mk`
- `luci-app-control-timewol/Makefile`: added `+luci-compat` to `LUCI_DEPENDS`
- `smartdns/Makefile`: removed the `smartdns-ui` package, npm build, rust build and `../../lang/rust/rust-package.mk` include
