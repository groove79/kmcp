## 🐤 K-MCP canary — 2026-11-30 10:46 KST (live)

✅ OK 22 · 🟡 DRIFT 1 · 🔴 BREAK 0 · 🔑 AUTH 4 · ⛔ DOWN 0 · ⚪ SKIP 4

| check | class | ms | note |
|---|---|---|---|
| `kr-biz-calendar.isBusinessDay` | ✅ OK | 21 |  |
| `kr-biz-calendar.taxCalendar` | ✅ OK | 23 |  |
| `hwp.convertRealFile` | ⚪ SKIP | 0 | needs CANARY_HWP_FILE — set CANARY_HWP_FILE=/path/to/any.hwp |
| `japan-bridge.searchRakuten` | ⚪ SKIP | 0 | needs RAKUTEN_APP_ID, RAKUTEN_ACCESS_KEY — https://webservice.rakuten.co.jp/app/create |
| `japan-bridge.searchYahoo` | ⚪ SKIP | 0 | needs YAHOO_JP_APP_ID — https://e.developer.yahoo.co.jp/register |
| `japan-bridge.fxRate` | ✅ OK | 1234 |  |
| `japan-bridge.landedCost` | ✅ OK | 1 |  |
| `public-data.checkBusiness` | ✅ OK | 200 |  |
| `public-data.holidays` | ✅ OK | 517 |  |
| `public-data.searchAddress` | ✅ OK | 82 |  |
| `public-data.aptTrades` | ✅ OK | 566 |  |
| `cafe24.listProducts` | ✅ OK | 2310 |  |
| `cafe24.getProduct` | ✅ OK | 820 |  |
| `cafe24.listOrders` | ✅ OK | 178 |  |
| `cafe24.listBoards` | ✅ OK | 427 |  |
| `cafe24.updateInventory` | ✅ OK | 2468 |  |
| `naver-commerce.listProducts` | ✅ OK | 188 |  |
| `naver-commerce.getProduct` | 🟡 DRIFT | 284 | removed originProduct.detailAttribute.optionInfo.optionCombinationGroupNames, originProduct.detailAttribute.optionInfo.optionCombinationGroupNames.optionGroupNa |
| `naver-commerce.listOrders` | ✅ OK | 100 |  |
| `naver-commerce.listInquiries` | ✅ OK | 91 |  |
| `naver-commerce.createDecoyProduct` | ✅ OK | 3080 |  |
| `kakao.me` | 🔑 AUTH | 71 | Kakao refresh token expired (~2 months). Run:  npx @appmonster/mcp-kakao auth |
| `kakao.sendToMe` | 🔑 AUTH | 69 | Kakao refresh token expired (~2 months). Run:  npx @appmonster/mcp-kakao auth |
| `toss-payments.listSettlements` | ✅ OK | 234 |  |
| `toss-payments.listTransactions` | ✅ OK | 5571 |  |
| `toss-payments.getPaymentNotFound` | ✅ OK | 63 |  |
| `delivery.listCarriers` | 🔑 AUTH | 47 | Delivery Tracker [UNAUTHENTICATED]: Invalid or expired token. — Check DELIVERY_TRACKER_CLIENT_ID / DELIVERY_TRACKER_CLIENT_SECRET (console.tracker.delivery → pr |
| `delivery.trackParcel` | 🔑 AUTH | 30 | Delivery Tracker [UNAUTHENTICATED]: Invalid or expired token. — Check DELIVERY_TRACKER_CLIENT_ID / DELIVERY_TRACKER_CLIENT_SECRET (console.tracker.delivery → pr |
| `coupang.listProducts` | ⚪ SKIP | 0 | needs COUPANG_ACCESS_KEY, COUPANG_SECRET_KEY, COUPANG_VENDOR_ID — https://wing.coupang.com → 추가판매정보 → OPEN API 키 |
| `popbill.checkAccount` | ✅ OK | 1260 |  |
| `popbill.searchTaxinvoices` | ✅ OK | 93 |  |
