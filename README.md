# 大大升學 上線版（study.dada-win.com）

靜態網站，直接放 GitHub Pages。

- `index.html`：整個網站（單一檔案）
- `assets/`：logo、老師照片、分享預覽圖 `og.jpg`
- `CNAME`：study.dada-win.com
- `.nojekyll`

## 預約表單
`index.html` 裡的 `var FORM_ENDPOINT` 是收件程式網址（dada-win 帳號的 Apps Script「官網諮詢_收件程式」）。
資料寫進試算表「官網諮詢」，通知信的收件人在該試算表的「設定」分頁修改。
網址留空時，頁面會顯示「線上預約尚未開通」，不會送出資料。

隱私說明在 `#privacy`。修改內容時，請同步更新頁面上的版本日期與表單送出的 `consent` 日期。

## 還沒開放的功能
購買、購物車、會員、上課教室、活動報名在這一版是收起來的。完整樣品在另一份檔案，接好後端再打開。
