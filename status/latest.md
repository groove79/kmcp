## 🐤 K-MCP canary — 2026-12-07 10:37 KST (live)

✅ OK 22 · 🟡 DRIFT 1 · 🔴 BREAK 0 · 🔑 AUTH 4 · ⛔ DOWN 0 · ⚪ SKIP 4

| check | class | ms | note |
|---|---|---|---|
| `kr-biz-calendar.isBusinessDay` | ✅ OK | 22 |  |
| `kr-biz-calendar.taxCalendar` | ✅ OK | 24 |  |
| `hwp.convertRealFile` | ⚪ SKIP | 0 | needs CANARY_HWP_FILE — set CANARY_HWP_FILE=/path/to/any.hwp |
| `japan-bridge.searchRakuten` | ⚪ SKIP | 0 | needs RAKUTEN_APP_ID, RAKUTEN_ACCESS_KEY — https://webservice.rakuten.co.jp/app/create |
| `japan-bridge.searchYahoo` | ⚪ SKIP | 0 | needs YAHOO_JP_APP_ID — https://e.developer.yahoo.co.jp/register |
| `japan-bridge.fxRate` | ✅ OK | 1399 |  |
| `japan-bridge.landedCost` | ✅ OK | 1 |  |
| `public-data.checkBusiness` | ✅ OK | 93 |  |
| `public-data.holidays` | ✅ OK | 439 |  |
| `public-data.searchAddress` | ✅ OK | 83 |  |
| `public-data.aptTrades` | ✅ OK | 121 |  |
| `cafe24.listProducts` | ✅ OK | 2653 |  |
| `cafe24.getProduct` | ✅ OK | 885 |  |
| `cafe24.listOrders` | ✅ OK | 286 |  |
| `cafe24.listBoards` | ✅ OK | 365 |  |
| `cafe24.updateInventory` | ✅ OK | 2673 |  |
| `naver-commerce.listProducts` | ✅ OK | 220 |  |
| `naver-commerce.getProduct` | 🟡 DRIFT | 195 | removed originProduct.detailAttribute.optionInfo.optionCombinationGroupNames, originProduct.detailAttribute.optionInfo.optionCombinationGroupNames.optionGroupNa |
| `naver-commerce.listOrders` | ✅ OK | 95 |  |
| `naver-commerce.listInquiries` | ✅ OK | 92 |  |
| `naver-commerce.createDecoyProduct` | ✅ OK | 2901 |  |
| `kakao.me` | 🔑 AUTH | 72 | Kakao refresh token expired (~2 months). Run:  npx @appmonster/mcp-kakao auth |
| `kakao.sendToMe` | 🔑 AUTH | 72 | Kakao refresh token expired (~2 months). Run:  npx @appmonster/mcp-kakao auth |
| `toss-payments.listSettlements` | ✅ OK | 377 |  |
| `toss-payments.listTransactions` | ✅ OK | 10785 |  |
| `toss-payments.getPaymentNotFound` | ✅ OK | 95 |  |
| `delivery.listCarriers` | 🔑 AUTH | 55 | Delivery Tracker [UNAUTHENTICATED]: Invalid or expired token. — Check DELIVERY_TRACKER_CLIENT_ID / DELIVERY_TRACKER_CLIENT_SECRET (console.tracker.delivery → pr |
| `delivery.trackParcel` | 🔑 AUTH | 40 | Delivery Tracker [UNAUTHENTICATED]: Invalid or expired token. — Check DELIVERY_TRACKER_CLIENT_ID / DELIVERY_TRACKER_CLIENT_SECRET (console.tracker.delivery → pr |
| `coupang.listProducts` | ⚪ SKIP | 0 | needs COUPANG_ACCESS_KEY, COUPANG_SECRET_KEY, COUPANG_VENDOR_ID — https://wing.coupang.com → 추가판매정보 → OPEN API 키 |
| `popbill.checkAccount` | ✅ OK | 1260 |  |
| `popbill.searchTaxinvoices` | ✅ OK | 62 |  |
