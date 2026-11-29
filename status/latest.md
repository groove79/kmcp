## 🐤 K-MCP canary — 2026-11-29 09:58 KST (live)

✅ OK 21 · 🟡 DRIFT 1 · 🔴 BREAK 1 · 🔑 AUTH 4 · ⛔ DOWN 0 · ⚪ SKIP 4

| check | class | ms | note |
|---|---|---|---|
| `kr-biz-calendar.isBusinessDay` | ✅ OK | 62 |  |
| `kr-biz-calendar.taxCalendar` | ✅ OK | 23 |  |
| `hwp.convertRealFile` | ⚪ SKIP | 0 | needs CANARY_HWP_FILE — set CANARY_HWP_FILE=/path/to/any.hwp |
| `japan-bridge.searchRakuten` | ⚪ SKIP | 0 | needs RAKUTEN_APP_ID, RAKUTEN_ACCESS_KEY — https://webservice.rakuten.co.jp/app/create |
| `japan-bridge.searchYahoo` | ⚪ SKIP | 0 | needs YAHOO_JP_APP_ID — https://e.developer.yahoo.co.jp/register |
| `japan-bridge.fxRate` | ✅ OK | 1412 |  |
| `japan-bridge.landedCost` | ✅ OK | 1 |  |
| `public-data.checkBusiness` | ✅ OK | 111 |  |
| `public-data.holidays` | ✅ OK | 1021 |  |
| `public-data.searchAddress` | ✅ OK | 138 |  |
| `public-data.aptTrades` | 🔴 BREAK | 452 | Cannot read properties of undefined (reading 'body') |
| `cafe24.listProducts` | ✅ OK | 3491 |  |
| `cafe24.getProduct` | ✅ OK | 1036 |  |
| `cafe24.listOrders` | ✅ OK | 192 |  |
| `cafe24.listBoards` | ✅ OK | 425 |  |
| `cafe24.updateInventory` | ✅ OK | 2549 |  |
| `naver-commerce.listProducts` | ✅ OK | 256 |  |
| `naver-commerce.getProduct` | 🟡 DRIFT | 190 | removed originProduct.detailAttribute.optionInfo.optionCombinationGroupNames, originProduct.detailAttribute.optionInfo.optionCombinationGroupNames.optionGroupNa |
| `naver-commerce.listOrders` | ✅ OK | 52 |  |
| `naver-commerce.listInquiries` | ✅ OK | 95 |  |
| `naver-commerce.createDecoyProduct` | ✅ OK | 2598 |  |
| `kakao.me` | 🔑 AUTH | 71 | Kakao refresh token expired (~2 months). Run:  npx @appmonster/mcp-kakao auth |
| `kakao.sendToMe` | 🔑 AUTH | 70 | Kakao refresh token expired (~2 months). Run:  npx @appmonster/mcp-kakao auth |
| `toss-payments.listSettlements` | ✅ OK | 352 |  |
| `toss-payments.listTransactions` | ✅ OK | 18523 |  |
| `toss-payments.getPaymentNotFound` | ✅ OK | 89 |  |
| `delivery.listCarriers` | 🔑 AUTH | 45 | Delivery Tracker [UNAUTHENTICATED]: Invalid or expired token. — Check DELIVERY_TRACKER_CLIENT_ID / DELIVERY_TRACKER_CLIENT_SECRET (console.tracker.delivery → pr |
| `delivery.trackParcel` | 🔑 AUTH | 45 | Delivery Tracker [UNAUTHENTICATED]: Invalid or expired token. — Check DELIVERY_TRACKER_CLIENT_ID / DELIVERY_TRACKER_CLIENT_SECRET (console.tracker.delivery → pr |
| `coupang.listProducts` | ⚪ SKIP | 0 | needs COUPANG_ACCESS_KEY, COUPANG_SECRET_KEY, COUPANG_VENDOR_ID — https://wing.coupang.com → 추가판매정보 → OPEN API 키 |
| `popbill.checkAccount` | ✅ OK | 1060 |  |
| `popbill.searchTaxinvoices` | ✅ OK | 68 |  |
