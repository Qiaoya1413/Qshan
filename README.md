# Qshan - Loon 自用配置仓库

个人维护的 **Loon (3.5+)** 插件与分流规则集仓库，统一采用标准目录分类与 Loon 3.5+ 规范语法编写，所有插件与规则均经过真机语法校验。

## 目录结构

```text
Qshan/
├── Plugins/                              # Loon 插件（统一 .plugin，Loon 3.5+ 语法）
│   ├── BaiduNetDisk_remove_ads.plugin    # 百度网盘去广告（保留字幕加载与自定义分享）
│   ├── KugouConcept_remove_ads.plugin    # 酷狗概念版去广告
│   ├── XiaobaiPrint_remove_ads.plugin    # 小白智慧打印去广告
│   └── myblockads.plugin                 # 自用多应用开屏与页面广告净化
└── Rules/                                # Loon 远程分流规则集（按策略类型标准分类，不含策略字段）
    ├── Direct/
    │   ├── AppleService.lsr              # 苹果推送 / Apple ID / App Store / iCloud 直连
    │   └── ChinaDirect.lsr               # 中国大陆常用应用、电商、银行、影音与资源站分流
    ├── Reject/
    │   ├── AppleUpdate.lsr               # 屏蔽苹果 iOS / macOS 系统更新
    │   └── Block.lsr                     # 广告与隐私追踪域名拦截
    └── Proxy/
        └── Proxy.lsr                     # 国际代理分流（AI / 开发 / Google / 社媒 / 流媒体 / 社区）
```

## 插件列表（Plugins）

| 插件名称 | 说明 | Raw 订阅地址 |
| :--- | :--- | :--- |
| 百度网盘去广告 | 移除开屏/贴片/卡片/弹窗/分享拿现金推广，保留视频字幕与自定义分享 | `https://raw.githubusercontent.com/Qiaoya1413/Qshan/main/Plugins/BaiduNetDisk_remove_ads.plugin` |
| 酷狗概念版去广告 | 移除酷狗概念版广告网关、初始化广告与 TME 广告追踪 | `https://raw.githubusercontent.com/Qiaoya1413/Qshan/main/Plugins/KugouConcept_remove_ads.plugin` |
| 小白智慧打印去广告 | 移除应用内广告卡片、Banner 横幅及第三方广告 SDK | `https://raw.githubusercontent.com/Qiaoya1413/Qshan/main/Plugins/XiaobaiPrint_remove_ads.plugin` |
| 自用去广告合集 | 多款国内常用 App 开屏与页面广告净化 | `https://raw.githubusercontent.com/Qiaoya1413/Qshan/main/Plugins/myblockads.plugin` |

## 规则集列表（Rules）

在 Loon 配置文件 `[Remote Rule]` 中引用时指定对应策略名即可：

| 分类 | 规则集 | 推荐策略 | Raw 订阅地址 |
| :--- | :--- | :--- | :--- |
| Direct | AppleService | `DIRECT` | `https://raw.githubusercontent.com/Qiaoya1413/Qshan/main/Rules/Direct/AppleService.lsr` |
| Direct | ChinaDirect | `境内策略` / `DIRECT` | `https://raw.githubusercontent.com/Qiaoya1413/Qshan/main/Rules/Direct/ChinaDirect.lsr` |
| Reject | AppleUpdate | `REJECT` | `https://raw.githubusercontent.com/Qiaoya1413/Qshan/main/Rules/Reject/AppleUpdate.lsr` |
| Reject | Block | `REJECT` | `https://raw.githubusercontent.com/Qiaoya1413/Qshan/main/Rules/Reject/Block.lsr` |
| Proxy | Proxy | `代理策略` / `PROXY` | `https://raw.githubusercontent.com/Qiaoya1413/Qshan/main/Rules/Proxy/Proxy.lsr` |

### `[Remote Rule]` 引用示例

```ini
[Remote Rule]
https://raw.githubusercontent.com/Qiaoya1413/Qshan/main/Rules/Reject/AppleUpdate.lsr, policy=REJECT, tag=屏蔽更新, enabled=false
https://raw.githubusercontent.com/Qiaoya1413/Qshan/main/Rules/Reject/Block.lsr, policy=REJECT, tag=广告净化, enabled=true
https://raw.githubusercontent.com/Qiaoya1413/Qshan/main/Rules/Proxy/Proxy.lsr, policy=代理策略, tag=自建分流, enabled=true
https://raw.githubusercontent.com/Qiaoya1413/Qshan/main/Rules/Direct/AppleService.lsr, policy=DIRECT, tag=苹果服务, enabled=true
https://raw.githubusercontent.com/Qiaoya1413/Qshan/main/Rules/Direct/ChinaDirect.lsr, policy=境内策略, tag=大陆分流, enabled=true
```
