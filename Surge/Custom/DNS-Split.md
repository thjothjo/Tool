# DNS 分流候選：實際直連驗收失敗，暫勿接入

狀態（2026-12-16）：Surge 內建 DNS 查詢至 Cloudflare 1.1.1.1 出現 5 秒 HTTP 超時；另測 Google 8.8.8.8 亦超時。本機已撤銷 Host 引用並恢復原設定，其他設備未接入。下列為保留供修正的候選設計，不是已可用的設定。需先驗證國外 DNS 的實際出站路徑，不能用 curl 查詢成功代替 Surge 原生驗收。

此片段按既有域名規則分類，不會按 IP 所在國即時判斷。修正及驗收通過前請勿使用；其他裝置應先核對自己的 Host 例外、規則分類和版本，不要因更新規則集直接全設備啟用。

- 全域保留阿里加密 DNS，國內及未分類域名保持原解析。
- 片段共 3,972 條 Host 對應：3,848 條 Cloudflare `https://1.1.1.1/dns-query`，124 條阿里優先例外。
- 分類來自 2026-12-16 目前 Mac 的既有規則；關鍵字、IP、GeoIP、複合條件與未確認分類不擅自轉換。
- 原 Host 別名和固定 IP 必須排在片段之前。AI／Claude 等連線出口不由本片段修改。
- Surge 的代理伺服器域名不使用 Host 對應，本片段不能宣稱修復節點域名解析超時。
- 原候選未啟用 encrypted-dns-follow-outbound-mode；實測此直連路徑失敗，正在評估獨立代理 DNS 路徑，尚未發布可用修正版。

已核對裝置的接入方式：在現有 `[Host]` 區段最後加入下行，保留原內容：

```ini
#!include https://raw.githubusercontent.com/thjothjo/Tool/X/Surge/Custom/DNS-Split.dconf
```

全域須保留既有阿里設定：

```ini
[General]
encrypted-dns-server = https://223.5.5.5/dns-query, https://223.6.6.6/dns-query
```

首次必須重新載入配置；單獨更新規則集不會新增 Host 引用。套用後用 Surge 自己的 DNS 查詢核對國內、國外來源，並驗證原 Host 別名及指定 AI 出口。失敗時撤銷本次新增的 Host 引用後重新載入，不改代理線路。不要用其他裝置的完整配置覆蓋本機。

官方機制：https://manual.nssurge.com/dns/local-dns-mapping.html 、https://manual.nssurge.com/dns/encrypted-dns.html 。
