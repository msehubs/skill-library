---
name: taiwan-life-info
description: 台灣生活即時查詢。使用者問連假與補班、彩券開獎或對獎、統一發票中獎號碼或對獎、油價與加油優惠、停班停課、停水、停電、中央補助（生育、育兒、托育、租金、長照等）時使用；透過免金鑰 MCP 查詢，回答標明資料日期。
retrieval:
  aliases:
    - 台灣生活即時查詢
    - 查連假
    - 彩券對獎
    - 發票對獎
    - 查油價
    - 停班停課
    - 查補助
  intents:
    - 查台灣連假與補班日
    - 查彩券開獎號碼與對獎
    - 查統一發票中獎號碼與對獎
    - 查中油油價與加油優惠
    - 查停班停課、停水、停電公告
    - 查中央政府補助津貼
---

# 台灣生活即時查詢（taiwan-life-info）

透過 penguindriver 台灣生活 MCP（`https://life.penguindriver.com/mcp`，免金鑰、免註冊、唯讀）查詢台灣生活資訊。以 MCP 用戶端連接此端點查詢；工具皆為唯讀。

## 可以查什麼（13 個工具）

1. 假日：`get_next_long_weekend`、`is_holiday`、`get_holidays`
2. 彩券：`get_lottery_results`、`check_lottery`（大樂透、威力彩、今彩539）
3. 發票：`get_invoice_numbers`、`check_invoice`
4. 油價：`get_fuel_prices`、`get_fuel_promos`
5. 公告：`get_work_school_closures`、`get_water_outages`、`get_power_outages`
6. 補助：`find_subsidies`（生育、育兒、托育、居住、長照、老人、身障、就業、教育、其他）

## 誠實邊界

1. 這是第三方彙整，不是官方來源。回答標明資料日期（開獎日、期別、油價生效日、補助與優惠的 checked 日期），金額與期限以官方公告為準。
2. 補助與加油優惠資料可能落後數月，引用時標明 checked 日期。
3. 停水查詢零筆時先看 `unavailable_sources`，有來源取不到就明說不完整。
4. 停電查詢盡量帶行政區，縣市範圍筆數可能上千。
5. 沒有天氣、交通、股價查詢，不要假裝本技能查得到；這類問題改用其他適當來源。

