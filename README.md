# 日常記帳（獨立版）

單一 HTML 檔的個人記帳網頁 App，粉色手帳風、手機優先。
資料**只存在瀏覽器的 localStorage**，不連任何伺服器、無外部資源依賴。

## 使用方式

- 直接用瀏覽器打開 `index.html` 即可使用。
- 部署到 GitHub Pages 後，用手機瀏覽器打開網址，再「加入主畫面」即可像 App 一樣點開。
  - 注意：localStorage 以網址（origin）為單位，換網址、換手機、清除瀏覽器資料，紀錄不會跟著走，請定期匯出備份。

## 功能

- 今日／本月總計、每日平均；眼睛按鈕一鍵隱藏所有金額（設定會記住）
- 記一筆：金額、分類、備註、日期、付款方式、信用卡公司（12 家常用銀行＋自訂）、
  台幣／日幣／美金與匯率（記住上次匯率）、手續費固定金額或百分比（0/1/1.5/2/3% 快選），即時預覽合計
- 花費明細：依日期分組、搜尋、依信用卡公司篩選、編輯、刪除；
  預設顯示「當月＋未結清」，可切換只看當月／只看未結清；
  信用卡項目標示未結帳／已結帳未繳與結帳、繳費日期；可「延期到下期」或取消延期
- 信用卡繳費：每家公司設定結帳日／繳費日，消費自動歸入帳單期別；
  依繳費日期排序（逾期最前、無待繳最後）；標記已繳／標記回未繳；
  銀行卡片預設收合，點名稱展開本期累積、待繳合計、累計手續費
- 每月週期性支出：三幣別＋手續費、每月幾號、開始／結束月份（預設長期）；
  到期自動記入（31 日遇 2 月記 28 日）、開始月份已到期補記、暫停期間不補記、
  刪掉已記入明細不重新產生；可暫停／恢復／編輯／刪除
- 月份切換、分類占比、每月預算
- 所有區塊可收合，狀態會記住
- 匯出／匯入 JSON 備份

## 資料格式（匯出 JSON）

```json
{
  "app": "expense-tracker",
  "version": 1,
  "exportedAt": "<ISO 時間>",
  "data": {
    "expenses": [
      { "id": "…", "date": "YYYY-MM-DD", "amount": 0, "currency": "TWD",
        "rate": 1, "feeType": "percent", "feeValue": 0,
        "category": "<分類>", "note": "<備註>", "paymentMethod": "<付款方式>",
        "company": "<信用卡公司>", "deferCount": 0 }
    ],
    "cards": { "<信用卡公司>": { "closingDay": 1, "paymentDay": 15 } },
    "recurring": [
      { "id": "…", "name": "<名稱>", "amount": 0, "currency": "TWD", "rate": 1,
        "feeType": "fixed", "feeValue": 0, "category": "<分類>", "dayOfMonth": 1,
        "paymentMethod": "<付款方式>", "company": "<信用卡公司>",
        "startMonth": "YYYY-MM", "endMonth": null, "active": true,
        "generated": {} }
    ],
    "budgets": { "YYYY-MM": 0 },
    "paidCycles": {},
    "settings": { "hideAmounts": false, "listMode": "all",
      "collapsed": {}, "expandedBanks": {}, "lastRates": { "JPY": "", "USD": "" } }
  }
}
```

欄位說明：

- `expenses[].amount` 為原幣金額；台幣合計 = `amount × rate ＋ 手續費`（四捨五入）。
  `feeType: "percent"` 時手續費 = 換算台幣 × `feeValue`%；`"fixed"` 時 `feeValue` 為台幣固定金額。
- `expenses[].deferCount` 為延期期數（0 = 未延期），帳單期別依此往後推。
- 由週期性支出產生的明細另有 `recurringId` 與 `recurringMonth`（YYYY-MM）。
- `paidCycles` 的 key 為 `公司|結帳日(YYYY-MM-DD)`，值 `true` 表示該期已繳。
- `recurring[].generated` 記錄每個月份的產生狀態，避免重複產生或刪後重生。
- 匯入時接受上述完整格式，也接受直接的 `data` 物件；匯入會覆蓋現有資料。

## 限制

- 資料只存本機瀏覽器，無雲端同步；請定期匯出 JSON 備份。
- 週期性支出在開啟頁面時才產生（開啟當下補記到期月份）。
- 與 Muse 空間版記帳是兩份獨立資料，不會自動同步。
