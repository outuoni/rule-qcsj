# 定制规则库（常用场景合集）

Loon、Quantumult X、Surge、Stash、Clash、Shadowrocket 每个平台一份，内容一致、格式按各平台规范转换。包含大陆直连、广告拦截、AI、流媒体、社交、Apple/Google、游戏购物、兜底代理等常用场景，去重后约 8.4 万条规则。

> 策略说明：`DIRECT`=直连，`REJECT`=拒绝，`PROXY`=代理。请确保你的配置里有名为 `PROXY` 的策略组，或把文件里的 `PROXY` 批量替换为你的策略组名。顺序很重要：直连与广告拦截在前，兜底代理在最后，请勿打乱。

## 平台链接

| 平台 | 文件 | Raw 链接 | 导入方式 |
| --- | --- | --- | --- |
| Loon | `Loon/plugin/Custom.lpx` | [Raw链接](https://raw.githubusercontent.com/outuoni/Loon-rule/main/Loon/plugin/Custom.lpx) | [一键导入](https://www.nsloon.com/openloon/import?plugin=https%3A%2F%2Fraw.githubusercontent.com%2Foutuoni%2FLoon-rule%2Fmain%2FLoon%2Fplugin%2FCustom.lpx) |
| Quantumult X | `QuantumultX/filter/Custom.list` | [Raw链接](https://raw.githubusercontent.com/outuoni/Loon-rule/main/QuantumultX/filter/Custom.list) | 在 QuanX 中添加为远程分流（filter_remote） |
| Surge | `Surge/module/Custom.sgmodule` | [Raw链接](https://raw.githubusercontent.com/outuoni/Loon-rule/main/Surge/module/Custom.sgmodule) | 在 Surge 中以模块形式安装 |
| Stash | `Stash/Custom.stoverride` | [Raw链接](https://raw.githubusercontent.com/outuoni/Loon-rule/main/Stash/Custom.stoverride) | 在 Stash 中添加为覆写（override） |
| Clash / Mihomo | `Clash/rule/Custom.yaml` | [Raw链接](https://raw.githubusercontent.com/outuoni/Loon-rule/main/Clash/rule/Custom.yaml) | 以 `behavior: classical` 的 rule-provider 引用，并在其后添加 `MATCH,PROXY` |
| Shadowrocket | `Shadowrocket/rule/Custom.list` | [Raw链接](https://raw.githubusercontent.com/outuoni/Loon-rule/main/Shadowrocket/rule/Custom.list) | 在 Shadowrocket 中添加为远程规则 |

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
