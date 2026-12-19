# 星ノ海琉璃 Fan art

收集大家送給星ノ海琉璃的圖。謝謝大家！
A collection of fan art for Hoshinoumi Ruri. Thank you, everyone!
星ノ海琉璃へのファンアートを集めています。ありがとうございます！

這些圖的著作權屬於原作者，請不要轉載、加工或用於 AI 學習。
The copyright of each picture belongs to its creator. Please do not repost, edit or use them for AI training.
各イラストの著作権は描いた方にあります。無断転載・加工・AI学習への利用はご遠慮ください。

網站：<https://hoshinoumiruri-vtuber.github.io/fanart/>

## 資料夾

| 資料夾 | 放什麼 |
|---|---|
| `general/` | 一般的 fan art，沒有特定主題（出道祝賀、生日快樂、紀念圖都放這裡） |
| `themes/<主題>/` | 有主題的企劃，一個主題一個資料夾，例如 `outfit-prediction-2026/` 是 2026 年新衣裝的預測圖 |
| `works.json` | 每張圖的作者、標題、主題。網站從這裡讀 |

## 檔名

`作者_內容.副檔名`，例如 `想貓_生日快樂.jpg`（內容只是方便自己分辨，網站不會顯示）。不知道作者就寫 `作者不明_內容`。同一張圖有兩個版本（例如有字和無字）時，在 `works.json` 的 `alt` 指向第二個檔案，網站會做成可以切換。

## 新增一張圖

1. 把圖放進 `general/`（或某個主題的資料夾）。
2. 在 `works.json` 的 `works` **最前面**補一筆（網站照這個順序排，新的在最上面）：`file`、`artist`（不知道作者就留空，網站不會標）。網站不替圖加標題，只標是誰畫的。
3. 有新的主題企劃時，在 `themes` 加一個主題，並建同名資料夾。

直接把圖丟進資料夾、沒有補 `works.json` 也可以，網站仍會顯示（作者從檔名取），但會排在最後面。
