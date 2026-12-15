# AI 与 OpenBot 同步配置

这是供现有配置引用的分离配置片段，不是完整配置，不包含代理密码、订阅地址、远程控制凭据或证书。

## 内容与设备范围

- `Yang的MacBook Pro`：AI 组固定为现有节点 `搬瓦工Tuic`，不再跟随通用 `Manual`；OpenBot 的 `openbot.run` 域族直连，支持直接连接 IP 时从 TLS SNI / HTTP Host 识别域名。
- 其他设备：仅当现有 AI 的完整定义（选项、参数和设备条件）与本片段非 Mac 定义完全相同时，才可引用 `[Proxy Group]`。定义或独立映射不同的设备保留原 AI 定义，不引用本片段的 `[Proxy Group]`。本片段不会为其他设备新增 OpenBot 规则。
- Claude、Gemini 应用及其他已有独立映射继续由原配置管理。

先确认设备已有片段中引用的节点和策略组。设备名与上述名称不一致时，不会套用该 Mac 的固定出口。

## 一次接入，后续从 GitHub 更新

目标 Mac，或已核对 AI 完整定义一致的设备：在原配置的 `[Proxy Group]` 中，于原 AI 定义位置用以下一行替换对应定义，保留其他组和原顺序。其余设备跳过此步骤，保留所有原 AI 定义，勿额外引入同名 AI：

```ini
#!include https://raw.githubusercontent.com/thjothjo/Tool/X/Surge/Custom/AI-OpenBot.dconf
```

仅目标 Mac：在原配置的 `[Rule]` 中，以同一行原位替换原来的 Mac 专用 `DOMAIN-SUFFIX,openbot.run,DIRECT...` 规则。若没有原规则，先核对前序规则不会优先命中，再在 `GEOIP` / `FINAL` 之前选择合适位置加入；不能只凭在 `FINAL` 前就认定生效。其他设备不需要为本次优化加入此引用：

```ini
#!include https://raw.githubusercontent.com/thjothjo/Tool/X/Surge/Custom/AI-OpenBot.dconf
```

同一文件的不同章节只会加载到对应章节。不要将此文件作为完整配置导入；不要同时保留重复的 AI 组定义。

首次只加入适用章节的引用；不满足策略组接入条件的设备不得加入 `[Proxy Group]` 引用。只点击“更新规则集”不能新增配置引用，也不能修改策略组；接入后更新/重新加载对应远程配置来源。

混合本地正文与 `#!include` 要求 iOS 5.22.0+ / Mac 6.9.0+；`[Proxy Group]` 混合来源编辑改进要求 iOS 6.1.0+ / Mac 6.13.0+。引用远程只读来源仍可能使对应章节只读。版本不满足时不要接入，也不要覆盖原完整配置。兼容性以 Surge 的配置格式官方文档及实际加载结果为准。

## 验证与回退

加载后检查 AI 的实际选择与服务出口，特别保留 Claude 独立出口。该 Mac 的 AI 节点不可用时不自动切换到别的出口。

回退时移除这两个引用，在原位置恢复接入前备份的 AI 定义与 OpenBot 规则；不替换节点、订阅或整份配置。

其他设备未实机加载时，只能说明 GitHub 文件已发布，不能声称设备已同步生效。

官方依据：

- https://manual.nssurge.com/profile/format.html
- https://manual.nssurge.com/profile/requirement.html
- https://manual.nssurge.com/rules/domain.html
