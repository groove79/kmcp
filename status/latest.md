## 🐤 K-MCP canary — 2026-12-14 17:54 KST (live)

✅ OK 20 · 🟡 DRIFT 3 · 🔴 BREAK 0 · 🔑 AUTH 4 · ⛔ DOWN 0 · ⚪ SKIP 4

| check | class | ms | note |
|---|---|---|---|
| `kr-biz-calendar.isBusinessDay` | ✅ OK | 20 |  |
| `kr-biz-calendar.taxCalendar` | ✅ OK | 29 |  |
| `hwp.convertRealFile` | ⚪ SKIP | 0 | needs CANARY_HWP_FILE — set CANARY_HWP_FILE=/path/to/any.hwp |
| `japan-bridge.searchRakuten` | ⚪ SKIP | 0 | needs RAKUTEN_APP_ID, RAKUTEN_ACCESS_KEY — https://webservice.rakuten.co.jp/app/create |
| `japan-bridge.searchYahoo` | ⚪ SKIP | 0 | needs YAHOO_JP_APP_ID — https://e.developer.yahoo.co.jp/register |
| `japan-bridge.fxRate` | ✅ OK | 1135 |  |
| `japan-bridge.landedCost` | ✅ OK | 1 |  |
| `public-data.checkBusiness` | ✅ OK | 125 |  |
| `public-data.holidays` | ✅ OK | 1283 |  |
| `public-data.searchAddress` | ✅ OK | 96 |  |
| `public-data.aptTrades` | ✅ OK | 106 |  |
| `cafe24.listProducts` | 🟡 DRIFT | 3607 | added products[].is_dropshipping |
| `cafe24.getProduct` | 🟡 DRIFT | 839 | added product.is_dropshipping, product.sync_default_shop_description |
| `cafe24.listOrders` | ✅ OK | 164 |  |
| `cafe24.listBoards` | ✅ OK | 379 |  |
| `cafe24.updateInventory` | ✅ OK | 2519 |  |
| `naver-commerce.listProducts` | ✅ OK | 468 |  |
| `naver-commerce.getProduct` | 🟡 DRIFT | 244 | removed originProduct.detailAttribute.optionInfo.optionCombinationGroupNames, originProduct.detailAttribute.optionInfo.optionCombinationGroupNames.optionGroupNa |
| `naver-commerce.listOrders` | ✅ OK | 123 |  |
| `naver-commerce.listInquiries` | ✅ OK | 60 |  |
| `naver-commerce.createDecoyProduct` | ✅ OK | 2877 |  |
| `kakao.me` | 🔑 AUTH | 75 | Kakao refresh token expired (~2 months). Run:  npx @appmonster/mcp-kakao auth |
| `kakao.sendToMe` | 🔑 AUTH | 76 | Kakao refresh token expired (~2 months). Run:  npx @appmonster/mcp-kakao auth |
| `toss-payments.listSettlements` | ✅ OK | 342 |  |
| `toss-payments.listTransactions` | ✅ OK | 5394 |  |
| `toss-payments.getPaymentNotFound` | ✅ OK | 86 |  |
| `delivery.listCarriers` | 🔑 AUTH | 96 | Delivery Tracker [UNAUTHENTICATED]: Invalid or expired token. — Check DELIVERY_TRACKER_CLIENT_ID / DELIVERY_TRACKER_CLIENT_SECRET (console.tracker.delivery → pr |
| `delivery.trackParcel` | 🔑 AUTH | 37 | Delivery Tracker [UNAUTHENTICATED]: Invalid or expired token. — Check DELIVERY_TRACKER_CLIENT_ID / DELIVERY_TRACKER_CLIENT_SECRET (console.tracker.delivery → pr |
| `coupang.listProducts` | ⚪ SKIP | 0 | needs COUPANG_ACCESS_KEY, COUPANG_SECRET_KEY, COUPANG_VENDOR_ID — https://wing.coupang.com → 추가판매정보 → OPEN API 키 |
| `popbill.checkAccount` | ✅ OK | 2319 |  |
| `popbill.searchTaxinvoices` | ✅ OK | 52 |  |
