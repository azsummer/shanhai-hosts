# 山海 hosts · 规则集（獬豸 xiezhi 内核）

「山海」模块使用的 hosts / 域名规则文件，随模块分发。文件名与格式保持原样，可直接按需取用。

## 文件

| 文件 | 有效条目 | 作用 |
|---|---:|---|
| `baseline.domains` | 76690 | 内置基线规则，一行一个域名。装好/开机即可拦，不依赖联网下载。来源为秋风 AWAvenue ∪ AdAway ∪（anti-AD ∩ GOODBYEADS ∩ AdRules ∩ 任一海外列表），已剔除 `allow.list` 中的域名 |
| `allow.list` | 174 | 内置放行（随模块更新），防止规则源误杀登录 / 支付 / 聊天 / 系统联网检测。只写精确域名，不整域放行 |
| `allow.upstream.list` | 112 | 上游白名单：对 AWAvenue / GOODBYEADS / AdAway / anti-AD 合并结果统一剔除误杀，行尾 `#` 注明出处 |
| `protect.list` | 101 | 「永不拦截」名单（Google FCM 推送链路等）。任何规则源和用户自定义拦截都不会写进 hosts |
| `oem_ov.list` | 65 | OPPO / 一加 / 真我（Heytap）与 vivo / iQOO 厂商广告及遥测域名，独立可开关组 |
| `httpdns.list` | 42 | HTTPDNS 拦截域名：App / 广告 SDK 解析不到这些域名时会退回系统 DNS，从而命中 hosts |
| `httpdns.ip` | 24 | 配合 `xgl run xiezhi guard on` 用 iptables 拒绝访问这些 HTTPDNS 服务 IP 的 TCP 80/443（纯 IP 端点 hosts 管不到） |
| `splash.rules` | 80 | 开屏广告缓存锁定规则：`包名<TAB或空格>相对路径`，`@sdcard:` 前缀表示 `/data/media/0/Android/data/<包名>/` |
| `categories.tsv` | 38 | 端点分类（`metrics` 等），只给所选订阅已收录的端点分类，`*.` 表示子域名 |

## 说明

- 各文件头部注释写明了生成时间、来源与重新生成方式（`docs/xiezhi-sources.md`、`docs/xiezhi-reference.md`），本仓库未包含这些 docs。
- 优先级：`protect.list`（永不拦截） > 用户自定义拦截 > `allow.list` / `allow.upstream.list`（内置放行）。
- 厂商组（`oem_ov.list`）可单独关闭，遇到厂商应用商店 / 主题 / 账号异常时先关它。
- 开屏缓存规则只锁「上级目录已存在」的路径；解锁用 `xgl run xiezhi unlock <包名>`。

## 文件时间

本仓库内容来自用户提供的 `山海hosts.zip`（2026-12-30 上传），文件时间戳为 zip 内的原始值。
