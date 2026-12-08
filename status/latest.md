## 🐤 K-MCP canary — 2026-12-08 15:40 KST (live)

✅ OK 22 · 🟡 DRIFT 1 · 🔴 BREAK 0 · 🔑 AUTH 4 · ⛔ DOWN 0 · ⚪ SKIP 4

| check | class | ms | note |
|---|---|---|---|
| `kr-biz-calendar.isBusinessDay` | ✅ OK | 21 |  |
| `kr-biz-calendar.taxCalendar` | ✅ OK | 27 |  |
| `hwp.convertRealFile` | ⚪ SKIP | 0 | needs CANARY_HWP_FILE — set CANARY_HWP_FILE=/path/to/any.hwp |
| `japan-bridge.searchRakuten` | ⚪ SKIP | 0 | needs RAKUTEN_APP_ID, RAKUTEN_ACCESS_KEY — https://webservice.rakuten.co.jp/app/create |
| `japan-bridge.searchYahoo` | ⚪ SKIP | 0 | needs YAHOO_JP_APP_ID — https://e.developer.yahoo.co.jp/register |
| `japan-bridge.fxRate` | ✅ OK | 1377 |  |
| `japan-bridge.landedCost` | ✅ OK | 1 |  |
| `public-data.checkBusiness` | ✅ OK | 186 |  |
| `public-data.holidays` | ✅ OK | 513 |  |
| `public-data.searchAddress` | ✅ OK | 102 |  |
| `public-data.aptTrades` | ✅ OK | 90 |  |
| `cafe24.listProducts` | ✅ OK | 3422 |  |
| `cafe24.getProduct` | ✅ OK | 969 |  |
| `cafe24.listOrders` | ✅ OK | 196 |  |
| `cafe24.listBoards` | ✅ OK | 373 |  |
| `cafe24.updateInventory` | ✅ OK | 2384 |  |
| `naver-commerce.listProducts` | ✅ OK | 236 |  |
| `naver-commerce.getProduct` | 🟡 DRIFT | 237 | removed originProduct.detailAttribute.optionInfo.optionCombinationGroupNames, originProduct.detailAttribute.optionInfo.optionCombinationGroupNames.optionGroupNa |
| `naver-commerce.listOrders` | ✅ OK | 80 |  |
| `naver-commerce.listInquiries` | ✅ OK | 119 |  |
| `naver-commerce.createDecoyProduct` | ✅ OK | 2648 |  |
| `kakao.me` | 🔑 AUTH | 73 | Kakao refresh token expired (~2 months). Run:  npx @appmonster/mcp-kakao auth |
| `kakao.sendToMe` | 🔑 AUTH | 72 | Kakao refresh token expired (~2 months). Run:  npx @appmonster/mcp-kakao auth |
| `toss-payments.listSettlements` | ✅ OK | 251 |  |
| `toss-payments.listTransactions` | ✅ OK | 14651 |  |
| `toss-payments.getPaymentNotFound` | ✅ OK | 76 |  |
| `delivery.listCarriers` | 🔑 AUTH | 46 | Delivery Tracker [UNAUTHENTICATED]: Invalid or expired token. — Check DELIVERY_TRACKER_CLIENT_ID / DELIVERY_TRACKER_CLIENT_SECRET (console.tracker.delivery → pr |
| `delivery.trackParcel` | 🔑 AUTH | 40 | Delivery Tracker [UNAUTHENTICATED]: Invalid or expired token. — Check DELIVERY_TRACKER_CLIENT_ID / DELIVERY_TRACKER_CLIENT_SECRET (console.tracker.delivery → pr |
| `coupang.listProducts` | ⚪ SKIP | 0 | needs COUPANG_ACCESS_KEY, COUPANG_SECRET_KEY, COUPANG_VENDOR_ID — https://wing.coupang.com → 추가판매정보 → OPEN API 키 |
| `popbill.checkAccount` | ✅ OK | 972 |  |
| `popbill.searchTaxinvoices` | ✅ OK | 94 |  |
