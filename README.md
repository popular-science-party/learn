# learn：互動教學網頁

popular-science-party 的互動式教學網頁，給上課教學與學生自學使用。
和主網站（popular-science-party.github.io，放教具與課堂碼系統）分開管理。

網址：https://popular-science-party.github.io/learn/

## 分類方式：年級 / 學科 / 網頁

```
learn/
├─ elementary/          國小
│  ├─ physics/          物理
│  │  ├─ electromagnet-lab.html  電磁鐵：如何增加電磁鐵的磁力
│  │  ├─ electromagnetic-world.html  奇妙的電磁世界：六年級單元課程流程
│  │  └─ heat-transfer.html  熱怎麼走：六年級熱對物質的影響
│  ├─ chemistry/        化學
│  │  ├─ combustion-lab.html   燃燒與氧氣：防災實驗手冊
│  │  └─ combustion-and-rust.html  快火與慢鏽：五年級燃燒與生鏽單元課程
│  ├─ biology/          生物
│  └─ earth/            地球科學
│     ├─ mountain-water.html  山上的水：六年級大氣中的水
│     ├─ typhoon-lab.html  颱風實驗室：九個可以動手做的颱風實驗（六年級延伸）
│     └─ weather-map.html  讀天氣圖：六年級天氣圖、鋒面與颱風（真實圖檔放在 weather-map-img/）
└─ junior/              國中（學科分法同上）
   └─ biology/
      └─ bio-atlas-ch1-5.html  國中生物科學圖鑑 Ch 1–5
```

- 每個網頁用「說明內容的英文檔名.html」，例如 `combustion-lab.html`。
- `index.html` 保留給之後的目錄介面（根目錄與各分類資料夾都一樣），網頁本身不要取名 index。
- 需要的學科資料夾等放第一個網頁時再建立。

## 網頁清單

| 年級 | 學科 | 網頁 | 網址 |
|---|---|---|---|
| 國小 | 化學 | 燃燒與氧氣：防災實驗手冊 | https://popular-science-party.github.io/learn/elementary/chemistry/combustion-lab.html |
| 國小 | 化學 | 快火與慢鏽：五年級燃燒與生鏽單元課程（12 站，含氧氣與生鏽的研究史） | https://popular-science-party.github.io/learn/elementary/chemistry/combustion-and-rust.html |
| 國小 | 物理 | 電磁鐵：如何增加電磁鐵的磁力 | https://popular-science-party.github.io/learn/elementary/physics/electromagnet-lab.html |
| 國小 | 物理 | 奇妙的電磁世界：六年級單元課程流程（14 站） | https://popular-science-party.github.io/learn/elementary/physics/electromagnetic-world.html |
| 國小 | 物理 | 熱怎麼走：六年級熱對物質的影響 | https://popular-science-party.github.io/learn/elementary/physics/heat-transfer.html |
| 國小 | 地球科學 | 山上的水：六年級大氣中的水 | https://popular-science-party.github.io/learn/elementary/earth/mountain-water.html |
| 國小 | 地球科學 | 讀天氣圖：六年級天氣圖、鋒面與颱風 | https://popular-science-party.github.io/learn/elementary/earth/weather-map.html |
| 國小 | 地球科學 | 颱風實驗室：九個可以動手做的颱風實驗（六年級延伸） | https://popular-science-party.github.io/learn/elementary/earth/typhoon-lab.html |
| 國中 | 生物 | 國中生物科學圖鑑（Ch 1–5 全冊 18 單元） | https://popular-science-party.github.io/learn/junior/biology/bio-atlas-ch1-5.html |
