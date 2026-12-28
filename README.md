# proxy-icons

代理软件策略组图标库，适用于 Clash / Mihomo / Loon / Quantumult X 等客户端。

全部图标为 400×400 正方形画布 PNG，内容为 400×300 长方形圆角居中，上下透明边适配按正方形显示的客户端。应用组使用官方品牌标志，地区组使用国旗。

![总览](https://raw.githubusercontent.com/bornin7une/proxy-icons/main/overview.png)

## 使用方法

在配置的策略组里把 `icon` 指向对应链接，例如：

```yaml
proxy-groups:
  - name: 默认代理
    type: select
    icon: https://raw.githubusercontent.com/bornin7une/proxy-icons/main/Default.png
```

## 策略组图标

| 策略组 | 文件 | 链接 |
|---|---|---|
| 默认代理 | `Default.png` | https://raw.githubusercontent.com/bornin7une/proxy-icons/main/Default.png |
| 智能容灾 | `Fallback.png` | https://raw.githubusercontent.com/bornin7une/proxy-icons/main/Fallback.png |
| 全部节点 | `AllNodes.png` | https://raw.githubusercontent.com/bornin7une/proxy-icons/main/AllNodes.png |
| 广告拦截 | `AdBlock.png` | https://raw.githubusercontent.com/bornin7une/proxy-icons/main/AdBlock.png |
| Anthropic | `Anthropic.png` | https://raw.githubusercontent.com/bornin7une/proxy-icons/main/Anthropic.png |
| Apple | `Apple.png` | https://raw.githubusercontent.com/bornin7une/proxy-icons/main/Apple.png |
| Google | `Google.png` | https://raw.githubusercontent.com/bornin7une/proxy-icons/main/Google.png |
| Meta | `Meta.png` | https://raw.githubusercontent.com/bornin7une/proxy-icons/main/Meta.png |
| Microsoft | `Microsoft.png` | https://raw.githubusercontent.com/bornin7une/proxy-icons/main/Microsoft.png |
| OpenAI | `OpenAI.png` | https://raw.githubusercontent.com/bornin7une/proxy-icons/main/OpenAI.png |
| TikTok | `TikTok.png` | https://raw.githubusercontent.com/bornin7une/proxy-icons/main/TikTok.png |
| YouTube | `YouTube.png` | https://raw.githubusercontent.com/bornin7une/proxy-icons/main/YouTube.png |
| Telegram | `Telegram.png` | https://raw.githubusercontent.com/bornin7une/proxy-icons/main/Telegram.png |
| X | `X.png` | https://raw.githubusercontent.com/bornin7une/proxy-icons/main/X.png |
| 流媒体 | `Streaming.png` | https://raw.githubusercontent.com/bornin7une/proxy-icons/main/Streaming.png |
| 软件分流 | `Software.png` | https://raw.githubusercontent.com/bornin7une/proxy-icons/main/Software.png |
| Germany | `Germany.png` | https://raw.githubusercontent.com/bornin7une/proxy-icons/main/Germany.png |
| Hong Kong | `HongKong.png` | https://raw.githubusercontent.com/bornin7une/proxy-icons/main/HongKong.png |
| Japan | `Japan.png` | https://raw.githubusercontent.com/bornin7une/proxy-icons/main/Japan.png |
| Korea | `Korea.png` | https://raw.githubusercontent.com/bornin7une/proxy-icons/main/Korea.png |
| Malaysia | `Malaysia.png` | https://raw.githubusercontent.com/bornin7une/proxy-icons/main/Malaysia.png |
| Netherlands | `Netherlands.png` | https://raw.githubusercontent.com/bornin7une/proxy-icons/main/Netherlands.png |
| Singapore | `Singapore.png` | https://raw.githubusercontent.com/bornin7une/proxy-icons/main/Singapore.png |
| Taiwan | `Taiwan.png` | https://raw.githubusercontent.com/bornin7une/proxy-icons/main/Taiwan.png |
| United Kingdom | `UnitedKingdom.png` | https://raw.githubusercontent.com/bornin7une/proxy-icons/main/UnitedKingdom.png |
| United States | `UnitedStates.png` | https://raw.githubusercontent.com/bornin7une/proxy-icons/main/UnitedStates.png |

## 全球国旗

`flags/` 目录收录 271 个国家和地区的国旗图标，规格相同，链接格式：

```
https://raw.githubusercontent.com/bornin7une/proxy-icons/main/flags/Japan.png
```

文件名使用国家英文名连写，如 `UnitedStatesofAmerica.png`、`SouthKorea.png`。

## SVG 版

`svg/` 目录是同一套图标的 SVG 版（策略组 26 个在 `svg/` 根下，国旗 271 个在 `svg/flags/`），适合支持 SVG 图标的客户端，如 Clash Verge。链接格式：

```
https://raw.githubusercontent.com/bornin7une/proxy-icons/main/svg/Default.svg
https://raw.githubusercontent.com/bornin7une/proxy-icons/main/svg/flags/Japan.svg
```
