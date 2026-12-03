## 🐤 K-MCP canary — 2026-12-04 05:27 KST (live)

✅ OK 20 · 🟡 DRIFT 2 · 🔴 BREAK 0 · 🔑 AUTH 4 · ⛔ DOWN 1 · ⚪ SKIP 4

| check | class | ms | note |
|---|---|---|---|
| `kr-biz-calendar.isBusinessDay` | ✅ OK | 20 |  |
| `kr-biz-calendar.taxCalendar` | ✅ OK | 24 |  |
| `hwp.convertRealFile` | ⚪ SKIP | 0 | needs CANARY_HWP_FILE — set CANARY_HWP_FILE=/path/to/any.hwp |
| `japan-bridge.searchRakuten` | ⚪ SKIP | 0 | needs RAKUTEN_APP_ID, RAKUTEN_ACCESS_KEY — https://webservice.rakuten.co.jp/app/create |
| `japan-bridge.searchYahoo` | ⚪ SKIP | 0 | needs YAHOO_JP_APP_ID — https://e.developer.yahoo.co.jp/register |
| `japan-bridge.fxRate` | ✅ OK | 1411 |  |
| `japan-bridge.landedCost` | ✅ OK | 0 |  |
| `public-data.checkBusiness` | ⛔ DOWN | 15037 | The operation was aborted due to timeout |
| `public-data.holidays` | ✅ OK | 420 |  |
| `public-data.searchAddress` | ✅ OK | 118 |  |
| `public-data.aptTrades` | ✅ OK | 169 |  |
| `cafe24.listProducts` | ✅ OK | 3720 |  |
| `cafe24.getProduct` | ✅ OK | 829 |  |
| `cafe24.listOrders` | ✅ OK | 188 |  |
| `cafe24.listBoards` | ✅ OK | 359 |  |
| `cafe24.updateInventory` | ✅ OK | 2500 |  |
| `naver-commerce.listProducts` | ✅ OK | 223 |  |
| `naver-commerce.getProduct` | 🟡 DRIFT | 232 | removed originProduct.detailAttribute.optionInfo.optionCombinationGroupNames, originProduct.detailAttribute.optionInfo.optionCombinationGroupNames.optionGroupNa |
| `naver-commerce.listOrders` | ✅ OK | 226 |  |
| `naver-commerce.listInquiries` | ✅ OK | 66 |  |
| `naver-commerce.createDecoyProduct` | ✅ OK | 2702 |  |
| `kakao.me` | 🔑 AUTH | 73 | Kakao refresh token expired (~2 months). Run:  npx @appmonster/mcp-kakao auth |
| `kakao.sendToMe` | 🔑 AUTH | 73 | Kakao refresh token expired (~2 months). Run:  npx @appmonster/mcp-kakao auth |
| `toss-payments.listSettlements` | ✅ OK | 389 |  |
| `toss-payments.listTransactions` | 🟡 DRIFT | 20004 | known issue: Toss test merchants: GET /v1/transactions never answers (observed 2026-10-21/22). Re-check after a live key is available. · Toss API GET /v1/transa |
| `toss-payments.getPaymentNotFound` | ✅ OK | 77 |  |
| `delivery.listCarriers` | 🔑 AUTH | 42 | Delivery Tracker [UNAUTHENTICATED]: Invalid or expired token. — Check DELIVERY_TRACKER_CLIENT_ID / DELIVERY_TRACKER_CLIENT_SECRET (console.tracker.delivery → pr |
| `delivery.trackParcel` | 🔑 AUTH | 27 | Delivery Tracker [UNAUTHENTICATED]: Invalid or expired token. — Check DELIVERY_TRACKER_CLIENT_ID / DELIVERY_TRACKER_CLIENT_SECRET (console.tracker.delivery → pr |
| `coupang.listProducts` | ⚪ SKIP | 0 | needs COUPANG_ACCESS_KEY, COUPANG_SECRET_KEY, COUPANG_VENDOR_ID — https://wing.coupang.com → 추가판매정보 → OPEN API 키 |
| `popbill.checkAccount` | ✅ OK | 1746 |  |
| `popbill.searchTaxinvoices` | ✅ OK | 85 |  |
