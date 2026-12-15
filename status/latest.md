## 🐤 K-MCP canary — 2026-12-15 23:57 KST (live)

✅ OK 20 · 🟡 DRIFT 3 · 🔴 BREAK 0 · 🔑 AUTH 4 · ⛔ DOWN 0 · ⚪ SKIP 4

| check | class | ms | note |
|---|---|---|---|
| `kr-biz-calendar.isBusinessDay` | ✅ OK | 238 |  |
| `kr-biz-calendar.taxCalendar` | ✅ OK | 1274 |  |
| `hwp.convertRealFile` | ⚪ SKIP | 0 | needs CANARY_HWP_FILE — set CANARY_HWP_FILE=/path/to/any.hwp |
| `japan-bridge.searchRakuten` | ⚪ SKIP | 0 | needs RAKUTEN_APP_ID, RAKUTEN_ACCESS_KEY — https://webservice.rakuten.co.jp/app/create |
| `japan-bridge.searchYahoo` | ⚪ SKIP | 0 | needs YAHOO_JP_APP_ID — https://e.developer.yahoo.co.jp/register |
| `japan-bridge.fxRate` | ✅ OK | 2955 |  |
| `japan-bridge.landedCost` | ✅ OK | 0 |  |
| `public-data.checkBusiness` | ✅ OK | 93 |  |
| `public-data.holidays` | ✅ OK | 509 |  |
| `public-data.searchAddress` | ✅ OK | 107 |  |
| `public-data.aptTrades` | ✅ OK | 146 |  |
| `cafe24.listProducts` | 🟡 DRIFT | 4091 | added products[].is_dropshipping |
| `cafe24.getProduct` | 🟡 DRIFT | 843 | added product.is_dropshipping, product.sync_default_shop_description |
| `cafe24.listOrders` | ✅ OK | 257 |  |
| `cafe24.listBoards` | ✅ OK | 376 |  |
| `cafe24.updateInventory` | ✅ OK | 2530 |  |
| `naver-commerce.listProducts` | ✅ OK | 277 |  |
| `naver-commerce.getProduct` | 🟡 DRIFT | 261 | removed originProduct.detailAttribute.optionInfo.optionCombinationGroupNames, originProduct.detailAttribute.optionInfo.optionCombinationGroupNames.optionGroupNa |
| `naver-commerce.listOrders` | ✅ OK | 109 |  |
| `naver-commerce.listInquiries` | ✅ OK | 49 |  |
| `naver-commerce.createDecoyProduct` | ✅ OK | 2707 |  |
| `kakao.me` | 🔑 AUTH | 71 | Kakao refresh token expired (~2 months). Run:  npx @appmonster/mcp-kakao auth |
| `kakao.sendToMe` | 🔑 AUTH | 72 | Kakao refresh token expired (~2 months). Run:  npx @appmonster/mcp-kakao auth |
| `toss-payments.listSettlements` | ✅ OK | 240 |  |
| `toss-payments.listTransactions` | ✅ OK | 14985 |  |
| `toss-payments.getPaymentNotFound` | ✅ OK | 55 |  |
| `delivery.listCarriers` | 🔑 AUTH | 47 | Delivery Tracker [UNAUTHENTICATED]: Invalid or expired token. — Check DELIVERY_TRACKER_CLIENT_ID / DELIVERY_TRACKER_CLIENT_SECRET (console.tracker.delivery → pr |
| `delivery.trackParcel` | 🔑 AUTH | 81 | Delivery Tracker [UNAUTHENTICATED]: Invalid or expired token. — Check DELIVERY_TRACKER_CLIENT_ID / DELIVERY_TRACKER_CLIENT_SECRET (console.tracker.delivery → pr |
| `coupang.listProducts` | ⚪ SKIP | 0 | needs COUPANG_ACCESS_KEY, COUPANG_SECRET_KEY, COUPANG_VENDOR_ID — https://wing.coupang.com → 추가판매정보 → OPEN API 키 |
| `popbill.checkAccount` | ✅ OK | 3031 |  |
| `popbill.searchTaxinvoices` | ✅ OK | 64 |  |
