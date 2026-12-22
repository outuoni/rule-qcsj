# Rule-Collection（规则合集）

本仓库为多平台规则合集，结构如下：

- **Loon LSR 规则库**：`Loon/rule/ShuntRules/`，668 个分类的 `.lsr` 文件，单独一个文件夹，索引见该目录 README。
- **六平台定制规则库**：Loon / Quantumult X / Surge / Stash / Clash / Shadowrocket，见下方自选策略版与固定策略版。
- 其余目录为各平台的插件、重写、脚本等。

# 定制规则库（常用场景合集）

Loon、Quantumult X、Surge、Stash、Clash、Shadowrocket 每个平台一份，内容一致、格式按各平台规范转换。包含大陆直连、广告拦截、AI、流媒体、社交、Apple/Google、游戏购物、兜底代理等常用场景，去重后约 8.4 万条规则。

> 策略说明：`DIRECT`=直连，`REJECT`=拒绝，`PROXY`=代理。请确保你的配置里有名为 `PROXY` 的策略组，或把文件里的 `PROXY` 批量替换为你的策略组名。顺序很重要：直连与广告拦截在前，兜底代理在最后，请勿打乱。

## 自选策略版（推荐）

每个场景一个文件，文件内不写死策略，导入时由你自己选择策略组。按表格顺序导入，兜底代理放最后。

| 场景 | 建议策略 | Loon | QuanX | Surge | Stash | Clash | Shadowrocket |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 局域网与大陆直连 | DIRECT | [Loon](https://raw.githubusercontent.com/outuoni/Rule-Collection/main/Loon/rule/Custom/ChinaDirect.list) | [QuanX](https://raw.githubusercontent.com/outuoni/Rule-Collection/main/QuantumultX/filter/Custom/ChinaDirect.list) | [Surge](https://raw.githubusercontent.com/outuoni/Rule-Collection/main/Surge/rule/Custom/ChinaDirect.list) | [Stash](https://raw.githubusercontent.com/outuoni/Rule-Collection/main/Stash/rule/Custom/ChinaDirect.yaml) | [Clash](https://raw.githubusercontent.com/outuoni/Rule-Collection/main/Clash/rule/Custom/ChinaDirect.yaml) | [Shadowrocket](https://raw.githubusercontent.com/outuoni/Rule-Collection/main/Shadowrocket/rule/Custom/ChinaDirect.list) |
| 广告拦截 | REJECT | [Loon](https://raw.githubusercontent.com/outuoni/Rule-Collection/main/Loon/rule/Custom/Advertising.list) | [QuanX](https://raw.githubusercontent.com/outuoni/Rule-Collection/main/QuantumultX/filter/Custom/Advertising.list) | [Surge](https://raw.githubusercontent.com/outuoni/Rule-Collection/main/Surge/rule/Custom/Advertising.list) | [Stash](https://raw.githubusercontent.com/outuoni/Rule-Collection/main/Stash/rule/Custom/Advertising.yaml) | [Clash](https://raw.githubusercontent.com/outuoni/Rule-Collection/main/Clash/rule/Custom/Advertising.yaml) | [Shadowrocket](https://raw.githubusercontent.com/outuoni/Rule-Collection/main/Shadowrocket/rule/Custom/Advertising.list) |
| AI 服务 | 代理组 | [Loon](https://raw.githubusercontent.com/outuoni/Rule-Collection/main/Loon/rule/Custom/AI.list) | [QuanX](https://raw.githubusercontent.com/outuoni/Rule-Collection/main/QuantumultX/filter/Custom/AI.list) | [Surge](https://raw.githubusercontent.com/outuoni/Rule-Collection/main/Surge/rule/Custom/AI.list) | [Stash](https://raw.githubusercontent.com/outuoni/Rule-Collection/main/Stash/rule/Custom/AI.yaml) | [Clash](https://raw.githubusercontent.com/outuoni/Rule-Collection/main/Clash/rule/Custom/AI.yaml) | [Shadowrocket](https://raw.githubusercontent.com/outuoni/Rule-Collection/main/Shadowrocket/rule/Custom/AI.list) |
| 流媒体 | 代理组 | [Loon](https://raw.githubusercontent.com/outuoni/Rule-Collection/main/Loon/rule/Custom/Streaming.list) | [QuanX](https://raw.githubusercontent.com/outuoni/Rule-Collection/main/QuantumultX/filter/Custom/Streaming.list) | [Surge](https://raw.githubusercontent.com/outuoni/Rule-Collection/main/Surge/rule/Custom/Streaming.list) | [Stash](https://raw.githubusercontent.com/outuoni/Rule-Collection/main/Stash/rule/Custom/Streaming.yaml) | [Clash](https://raw.githubusercontent.com/outuoni/Rule-Collection/main/Clash/rule/Custom/Streaming.yaml) | [Shadowrocket](https://raw.githubusercontent.com/outuoni/Rule-Collection/main/Shadowrocket/rule/Custom/Streaming.list) |
| 社交与通讯 | 代理组 | [Loon](https://raw.githubusercontent.com/outuoni/Rule-Collection/main/Loon/rule/Custom/Social.list) | [QuanX](https://raw.githubusercontent.com/outuoni/Rule-Collection/main/QuantumultX/filter/Custom/Social.list) | [Surge](https://raw.githubusercontent.com/outuoni/Rule-Collection/main/Surge/rule/Custom/Social.list) | [Stash](https://raw.githubusercontent.com/outuoni/Rule-Collection/main/Stash/rule/Custom/Social.yaml) | [Clash](https://raw.githubusercontent.com/outuoni/Rule-Collection/main/Clash/rule/Custom/Social.yaml) | [Shadowrocket](https://raw.githubusercontent.com/outuoni/Rule-Collection/main/Shadowrocket/rule/Custom/Social.list) |
| Apple 与 Microsoft | DIRECT | [Loon](https://raw.githubusercontent.com/outuoni/Rule-Collection/main/Loon/rule/Custom/AppleMicrosoft.list) | [QuanX](https://raw.githubusercontent.com/outuoni/Rule-Collection/main/QuantumultX/filter/Custom/AppleMicrosoft.list) | [Surge](https://raw.githubusercontent.com/outuoni/Rule-Collection/main/Surge/rule/Custom/AppleMicrosoft.list) | [Stash](https://raw.githubusercontent.com/outuoni/Rule-Collection/main/Stash/rule/Custom/AppleMicrosoft.yaml) | [Clash](https://raw.githubusercontent.com/outuoni/Rule-Collection/main/Clash/rule/Custom/AppleMicrosoft.yaml) | [Shadowrocket](https://raw.githubusercontent.com/outuoni/Rule-Collection/main/Shadowrocket/rule/Custom/AppleMicrosoft.list) |
| Apple 媒体与 Google/GitHub | 代理组 | [Loon](https://raw.githubusercontent.com/outuoni/Rule-Collection/main/Loon/rule/Custom/GoogleGitHub.list) | [QuanX](https://raw.githubusercontent.com/outuoni/Rule-Collection/main/QuantumultX/filter/Custom/GoogleGitHub.list) | [Surge](https://raw.githubusercontent.com/outuoni/Rule-Collection/main/Surge/rule/Custom/GoogleGitHub.list) | [Stash](https://raw.githubusercontent.com/outuoni/Rule-Collection/main/Stash/rule/Custom/GoogleGitHub.yaml) | [Clash](https://raw.githubusercontent.com/outuoni/Rule-Collection/main/Clash/rule/Custom/GoogleGitHub.yaml) | [Shadowrocket](https://raw.githubusercontent.com/outuoni/Rule-Collection/main/Shadowrocket/rule/Custom/GoogleGitHub.list) |
| 游戏与购物 | 代理组 | [Loon](https://raw.githubusercontent.com/outuoni/Rule-Collection/main/Loon/rule/Custom/GamesShopping.list) | [QuanX](https://raw.githubusercontent.com/outuoni/Rule-Collection/main/QuantumultX/filter/Custom/GamesShopping.list) | [Surge](https://raw.githubusercontent.com/outuoni/Rule-Collection/main/Surge/rule/Custom/GamesShopping.list) | [Stash](https://raw.githubusercontent.com/outuoni/Rule-Collection/main/Stash/rule/Custom/GamesShopping.yaml) | [Clash](https://raw.githubusercontent.com/outuoni/Rule-Collection/main/Clash/rule/Custom/GamesShopping.yaml) | [Shadowrocket](https://raw.githubusercontent.com/outuoni/Rule-Collection/main/Shadowrocket/rule/Custom/GamesShopping.list) |
| 兜底代理 | 代理组 | [Loon](https://raw.githubusercontent.com/outuoni/Rule-Collection/main/Loon/rule/Custom/ProxyFallback.list) | [QuanX](https://raw.githubusercontent.com/outuoni/Rule-Collection/main/QuantumultX/filter/Custom/ProxyFallback.list) | [Surge](https://raw.githubusercontent.com/outuoni/Rule-Collection/main/Surge/rule/Custom/ProxyFallback.list) | [Stash](https://raw.githubusercontent.com/outuoni/Rule-Collection/main/Stash/rule/Custom/ProxyFallback.yaml) | [Clash](https://raw.githubusercontent.com/outuoni/Rule-Collection/main/Clash/rule/Custom/ProxyFallback.yaml) | [Shadowrocket](https://raw.githubusercontent.com/outuoni/Rule-Collection/main/Shadowrocket/rule/Custom/ProxyFallback.list) |

各平台选择策略的方式：

- **Loon / Shadowrocket**：添加远程规则时，在界面里为每个文件选择策略。
- **Quantumult X**：`filter_remote` 添加时加 `force-policy=你选择的策略`，覆盖文件内的占位策略名。
- **Surge**：`RULE-SET,文件URL,你选择的策略`
- **Stash / Clash**：先以 rule-provider（`behavior: classical`）引用文件，再用 `RULE-SET,名称,你选择的策略` 指定策略；Clash 最后另加 `MATCH,你选择的策略` 兜底。

## 固定策略版

下面每个平台一份的合集文件已写死 `DIRECT` / `REJECT` / `PROXY`，适合配置里已有 `PROXY` 策略组、想一次导入的用户。

## 平台链接（固定策略版）

| 平台 | 文件 | Raw 链接 | 导入方式 |
| --- | --- | --- | --- |
| Loon | `Loon/plugin/Custom.lpx` | [Raw链接](https://raw.githubusercontent.com/outuoni/Rule-Collection/main/Loon/plugin/Custom.lpx) | [一键导入](https://www.nsloon.com/openloon/import?plugin=https%3A%2F%2Fraw.githubusercontent.com%2Foutuoni%2FLoon-rule%2Fmain%2FLoon%2Fplugin%2FCustom.lpx) |
| Quantumult X | `QuantumultX/filter/Custom.list` | [Raw链接](https://raw.githubusercontent.com/outuoni/Rule-Collection/main/QuantumultX/filter/Custom.list) | 在 QuanX 中添加为远程分流（filter_remote） |
| Surge | `Surge/module/Custom.sgmodule` | [Raw链接](https://raw.githubusercontent.com/outuoni/Rule-Collection/main/Surge/module/Custom.sgmodule) | 在 Surge 中以模块形式安装 |
| Stash | `Stash/Custom.stoverride` | [Raw链接](https://raw.githubusercontent.com/outuoni/Rule-Collection/main/Stash/Custom.stoverride) | 在 Stash 中添加为覆写（override） |
| Clash / Mihomo | `Clash/rule/Custom.yaml` | [Raw链接](https://raw.githubusercontent.com/outuoni/Rule-Collection/main/Clash/rule/Custom.yaml) | 以 `behavior: classical` 的 rule-provider 引用，并在其后添加 `MATCH,PROXY` |
| Shadowrocket | `Shadowrocket/rule/Custom.list` | [Raw链接](https://raw.githubusercontent.com/outuoni/Rule-Collection/main/Shadowrocket/rule/Custom.list) | 在 Shadowrocket 中添加为远程规则 |

## 场景分类

| 顺序 | 场景 | 策略 | 包含分类 |
| --- | --- | --- | --- |
| 1 | 局域网与大陆直连 | DIRECT | Lan、China、ChinaMedia、Alibaba、Tencent、Baidu、ByteDance、WeChat、BiliBili |
| 2 | 广告拦截 | REJECT | AdvertisingLite |
| 3 | AI 服务 | PROXY | OpenAI、Anthropic、BardAI |
| 4 | 流媒体 | PROXY | GlobalMedia、YouTube、Netflix、Disney、HBO、Spotify、TikTok |
| 5 | 社交与通讯 | PROXY | Telegram、Twitter、Facebook、Instagram、Discord、Reddit |
| 6 | Apple 与 Microsoft | DIRECT | Apple、Microsoft |
| 7 | Apple 媒体与 Google/GitHub | PROXY | AppleMedia、Google、GitHub |
| 8 | 游戏与购物 | PROXY | Steam、Epic、Nintendo、PlayStation、Xbox、Amazon、PayPal |
| 9 | 兜底代理 | PROXY | ProxyLite、Global |

## 来源与许可证

- 数据来源：[blackmatrix7/ios_rule_script](https://github.com/blackmatrix7/ios_rule_script)（GPL-2.0）
- 分类合并参考：[luestr/ShuntRules](https://github.com/luestr/ShuntRules)
- 索引形式参考：[fmz200/wool_scripts](https://github.com/fmz200/wool_scripts/blob/main/README-RULE.md)
- 全部 668 个分类的单文件版本见 `Loon/rule/ShuntRules/` 目录。
