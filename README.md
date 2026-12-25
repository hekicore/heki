# Heki

📚 文档: https://hekicore.github.io/heki-docs/

当前稳定版：`v1.3.2`；发布日期：`2026-12-26`。支持 Linux amd64 / arm64。

- **多目标 UDP**。SS、SS2022、SSR 混淆单端口、Hysteria2、TUIC、Trojan、Mieru、UoT 和 XUDP 可在同一关联、地址族及直连绑定地址下复用出口端口。[验证方法](https://hekicore.github.io/heki-docs/#/other/udp-full-cone)
- **Hysteria2**。支持 Gecko 混淆和 UDP 端口跳跃。默认只输出端口转发计划，自动管理 nftables 需要显式开启。
- **PPanel**。支持 listener v2 多监听和独立上报，兼容原有单监听。使用自签证书时请核对订阅指纹。
- **稳定性**。修复 SSR 切换目标时的误投，改进 Mux 子流回收、XHTTP 关闭和证书续期。

升级前备份完整实例配置目录和 Docker Compose/环境配置。流量状态需要可写且持久化的目录；只读配置挂载请另设 `ip_user_cache_save_dir`。详见 [流量上报](https://hekicore.github.io/heki-docs/#/other/traffic-accounting) 与 [升级回退](https://hekicore.github.io/heki-docs/#/other/upgrade-rollback)。

安装脚本用户执行 `heki update 1.3.2`；Docker 使用 `hekicore/heki:1.3.2` 或 `latest`，执行 `docker compose pull` 和 `docker compose up -d`。仅重启旧容器不会更新程序。Release 提供 `SHA256SUMS` 与新版程序自动更新所用的 `SHA256SUMS.sig`，客户无需配置签名私钥。

VMess AEAD 订阅建议删除 `alterId` 字段；旧客户端使用 MD5 时显式下发 `alterId>0` 并按需设置 `force_vmess_md5`。Heki 保留面板显式 alterId 优先及原认证兼容规则。

XBoard 默认 XHTTP 模板的字符串范围、布尔字符串、headers 数组和不完整 downloadSettings 占位已兼容。VMess/VLESS/Trojan 支持面板下发；AnyTLS 运行时支持 XHTTP，但仍取决于面板是否下发完整 network/networkSettings。XiaoV2Board v2node 兼容与原 SS/SS2022 加密及帧格式保持不变。

[完整发布说明](https://github.com/hekicore/heki/releases/tag/v1.3.2) · [主副配置及示例](https://hekicore.github.io/heki-docs/#/heki/heki-config)
