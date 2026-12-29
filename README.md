# PT1570-R10-4GE ImageBuilder 打包（pon+honk）

预编译包组装固件，不从源码全编（打包几分钟）。

## 现状（2026-12-28 核查）

- lt8864/rtl9617c-immortalwrt、crysister/rtl9617c-immortalwrt、
  lt8864/rtl9617c-openwrt-CI 均**无 ImageBuilder 资产**（release 只有固件）。
- PON：`rtl9617c-pon-control` + `rtl9617c-pe-offload` + `omcproxy` 本就在
  DEVICE_PACKAGES，刚编好的 honk 固件已含；缺的是 LuCI 套件
  `luci-app-rtl9617c-pon` + 中文（上游 apply-extra-packages.sh 默认开，
  我们的 honk 脚手架没跑它）。
- honk 依赖 `vmlinux-btf-builtin`（虚包）与 kmod-sched-core/bpf、kmod-veth
  均随同一次全编进 IB 包仓库，打包时自动满足；外部 honk apk 可放 IB
  `packages/` 目录注入（APK 版 IB 自动重建索引）。

## 用法

1. 一次性：跑 `build-imagebuilder` workflow（全编约 2 小时，含
   CONFIG_IB=y + IB_STANDALONE + PON/PE/QoS/IPTV/状态挂件 LuCI 编为模块），
   产出 ImageBuilder 并发布 release `imagebuilder-<sha>`。
2. 之后每次：跑 `package-image` workflow（默认取最新 IB release），
   `make image PROFILE=youhua_pt1570_r10_4ge PACKAGES=... FILES=...`
   组装，校验 manifest 含 pon+honk，上传 artifact。约 3–8 分钟。
   - 包清单 `config/packages.txt` = 全编 config 的 =y 包（IB 默认包集
     只有 DEFAULT+DEVICE，不列全会丢 LuCI/honk）。
   - `extra_packages` 输入默认加 PON LuCI 套件，可加 pe/qos/iptv/status-temp。
   - `files/` overlay 带 bpffs 与 flow-offload 默认关（honk 需要）。

## 注意

- IB 内核固定为产出它的那次全编内核（BTF 已开）；换内核/上游大更新需重跑第 1 步。
- 刷机只用 `*-squashfs-sysupgrade.itb`，recovery 不能当 sysupgrade。

## doona

daeuniverse/openwrt-packages 没有独立 doona 包：honk 以 native-ui 特性在编译时内嵌 doona 面板，经 native API 的 /ui 提供。pon+honk 打包固件已含 doona，无需额外包或全编。
