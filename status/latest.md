## 🐤 K-MCP canary — 2026-12-12 19:26 KST (live)

✅ OK 19 · 🟡 DRIFT 4 · 🔴 BREAK 0 · 🔑 AUTH 4 · ⛔ DOWN 0 · ⚪ SKIP 4

| check | class | ms | note |
|---|---|---|---|
| `kr-biz-calendar.isBusinessDay` | ✅ OK | 20 |  |
| `kr-biz-calendar.taxCalendar` | ✅ OK | 34 |  |
| `hwp.convertRealFile` | ⚪ SKIP | 0 | needs CANARY_HWP_FILE — set CANARY_HWP_FILE=/path/to/any.hwp |
| `japan-bridge.searchRakuten` | ⚪ SKIP | 0 | needs RAKUTEN_APP_ID, RAKUTEN_ACCESS_KEY — https://webservice.rakuten.co.jp/app/create |
| `japan-bridge.searchYahoo` | ⚪ SKIP | 0 | needs YAHOO_JP_APP_ID — https://e.developer.yahoo.co.jp/register |
| `japan-bridge.fxRate` | ✅ OK | 1389 |  |
| `japan-bridge.landedCost` | ✅ OK | 0 |  |
| `public-data.checkBusiness` | ✅ OK | 90 |  |
| `public-data.holidays` | ✅ OK | 387 |  |
| `public-data.searchAddress` | ✅ OK | 110 |  |
| `public-data.aptTrades` | ✅ OK | 340 |  |
| `cafe24.listProducts` | 🟡 DRIFT | 2344 | added products[].is_dropshipping |
| `cafe24.getProduct` | 🟡 DRIFT | 872 | added product.is_dropshipping, product.sync_default_shop_description |
| `cafe24.listOrders` | ✅ OK | 177 |  |
| `cafe24.listBoards` | ✅ OK | 395 |  |
| `cafe24.updateInventory` | ✅ OK | 2497 |  |
| `naver-commerce.listProducts` | ✅ OK | 206 |  |
| `naver-commerce.getProduct` | 🟡 DRIFT | 250 | removed originProduct.detailAttribute.optionInfo.optionCombinationGroupNames, originProduct.detailAttribute.optionInfo.optionCombinationGroupNames.optionGroupNa |
| `naver-commerce.listOrders` | ✅ OK | 161 |  |
| `naver-commerce.listInquiries` | ✅ OK | 74 |  |
| `naver-commerce.createDecoyProduct` | ✅ OK | 2729 |  |
| `kakao.me` | 🔑 AUTH | 72 | Kakao refresh token expired (~2 months). Run:  npx @appmonster/mcp-kakao auth |
| `kakao.sendToMe` | 🔑 AUTH | 72 | Kakao refresh token expired (~2 months). Run:  npx @appmonster/mcp-kakao auth |
| `toss-payments.listSettlements` | ✅ OK | 281 |  |
| `toss-payments.listTransactions` | 🟡 DRIFT | 20006 | known issue: Toss test merchants: GET /v1/transactions never answers (observed 2026-10-21/22). Re-check after a live key is available. · Toss API GET /v1/transa |
| `toss-payments.getPaymentNotFound` | ✅ OK | 86 |  |
| `delivery.listCarriers` | 🔑 AUTH | 45 | Delivery Tracker [UNAUTHENTICATED]: Invalid or expired token. — Check DELIVERY_TRACKER_CLIENT_ID / DELIVERY_TRACKER_CLIENT_SECRET (console.tracker.delivery → pr |
| `delivery.trackParcel` | 🔑 AUTH | 40 | Delivery Tracker [UNAUTHENTICATED]: Invalid or expired token. — Check DELIVERY_TRACKER_CLIENT_ID / DELIVERY_TRACKER_CLIENT_SECRET (console.tracker.delivery → pr |
| `coupang.listProducts` | ⚪ SKIP | 0 | needs COUPANG_ACCESS_KEY, COUPANG_SECRET_KEY, COUPANG_VENDOR_ID — https://wing.coupang.com → 추가판매정보 → OPEN API 키 |
| `popbill.checkAccount` | ✅ OK | 2434 |  |
| `popbill.searchTaxinvoices` | ✅ OK | 85 |  |
