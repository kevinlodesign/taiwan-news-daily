# taiwan-news-daily

每日台灣國際新聞摘要：整理世界各國媒體對台灣的報導，每天台北時間 06:00 前更新。

網站：https://kevinlodesign.github.io/taiwan-news-daily/

## 結構

```
data/YYYY-MM-DD.json   每日資料（唯一需要手動或自動新增的檔案）
scripts/build.py       由 data/ 產生 days/*.html 與 index.html
assets/style.css       樣式（含列印／PDF 版面）
days/                  產生的每日頁面
index.html             產生的首頁
```

## 每日更新

```bash
# 新增 data/2026-11-13.json 後
python3 scripts/build.py
git add -A && git commit -m "news: 2026-11-13" && git push
```

## JSON 格式

```json
{
  "date": "2026-11-13",
  "window": "2026-11-12 06:00 – 2026-11-13 05:00（台北時間）",
  "highlights": ["重點一", "重點二", "重點三"],
  "categories": [
    {
      "id": "security", "name": "兩岸與軍事安全",
      "items": [{
        "title": "繁中標題",
        "summary": "2～3 句改寫摘要",
        "prc": false,
        "tag": "選填，例如：持續追蹤",
        "sources": [{"outlet": "Reuters", "time": "11/13 03:10", "url": "https://..."}],
        "local": [{"outlet": "中央社", "note": "報導重點差異", "url": "https://..."}],
        "note": "選填，例如：只找到台灣媒體報導"
      }]
    }
  ],
  "search_notes": {"not_found": ["..."], "paywalled": ["..."]}
}
```

分類 id 固定為 6 類：

| id | 名稱 |
|---|---|
| `security` | 兩岸與軍事安全 |
| `diplomacy` | 國際外交 |
| `finance` | 經濟財經 |
| `semiconductor` | 半導體與供應鏈 |
| `tech` | 科技與產業 |
| `society` | 社會、文化、觀光、運動 |

## 編輯重點：財經優先（2026-12-16 起）

每日摘要以**國際經濟、財經，以及與台灣相關的財經新聞**為主軸，其他分類照常收錄但比重降低。

**則數配置**（總數仍為 15～25 則）
- `finance` 至少 5 則，`finance` 加 `semiconductor` 合計至少占全部的 40%。
- 「今日 3 大重點」至少 1 點是財經或市場新聞。

**`finance` 要涵蓋的內容**
1. **台灣市場快照**（每天固定 1 則）：加權指數收盤與漲跌、外資買賣超、新台幣收盤價與升貶、台積電收盤價。查不到的數字標「待確認」。
2. **台灣總體經濟**：出口與外銷訂單、GDP 與經濟成長預測、CPI、央行利率與匯率政策、主權基金、外資動向、關稅與對美貿易談判。
3. **影響台灣的國際經濟**：Fed、日銀、歐洲央行、中國人行的利率決策；美國關稅與美中貿易休戰；美國 CPI、就業等重要數據；美股與亞洲股市大幅波動；油價與美元走勢。這類新聞可以收錄，即使原文沒有直接提到台灣；但「對台灣的影響」只能寫來源有提到的內容，不可自行推論。
4. 國際經濟新聞放在 `finance`；晶片、AI 供應鏈和出口管制仍放在 `semiconductor`。

**搜尋建議**
- 國際財經媒體：Bloomberg、Reuters、FT、WSJ、CNBC、Nikkei Asia（日經）、MarketScreener、Investing.com。
- 關鍵字：Taiex、Taiwan dollar、Taiwan exports、Taiwan central bank、foreign investors Taiwan stocks、Taiwan GDP forecast、Fed rate decision、US tariffs、Asian markets、台股 外資、新台幣 收盤、出口 海關。
- 台灣財經對照：除中央社、聯合報、自由時報外，也可以用經濟日報、工商時報、鉅亨網做 local 對照。

## 配圖

不放圖片，網站維持純文字。

## 選舉民調

不收錄任何選舉民調內容，包括支持度、得票率、領先或落後、勝選預測、民調排名，全年適用。依公職人員選舉罷免法第 53 條，投票日前 10 日起不得發布、報導、評論或引述選舉民調，違者處 50 萬至 500 萬元罰鍰。
