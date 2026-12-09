---
guide: skeleton
category: ui-components
upstream: https://github.com/GoogleChrome/modern-web-guidance/blob/main/skills/modern-web-guidance/guides/ui-components/skeleton.md
first_seen: 2026-12-09（v1.0.4）
license: CC-BY-4.0（上游指南）
---

# 骨架載入畫面

%% line-start id="mwg:skeleton" %%
## 用 `clip-path: shape()` 在真實元素上畫出圓角、長短不一的文字條，擋掉漸層假造的方塊
- 做法：容器加 `aria-busy="true"`（以 `.skeleton` 限定），所有骨架樣式都只掛在這個鉤子下，拿掉屬性就還原真內容；標題、段落、獨立連結把文字設透明、填 `--skeleton-tone`，再以 `clip-path: var(--bars)` 切成文字條。每條是同一個 `shape()` 裡的一個封閉子路徑，由 `@function --skeleton-bar()` 依行號與結束位置產生；條高 `1.25cap`、行距由 `1lh` 推出，`min-block-size: calc(var(--lines) * 1lh)` 預留真實行數的高度
- 對手：用 `text-decoration` 或漸層假造文字條，做不出圓角端點與長短不一的條（引用："bars can have rounded ends and variable lengths, which `text-decoration` and gradient tricks cannot do."）
- 退路：保住主要行為——退回每個元素一塊圓角實心色塊，失去多行文字條與長短變化，版面預留仍在
- 解鎖：在原本的語意元素上用 `shape()` 畫出圓角、長短不一的多行文字條，標記不必為骨架改寫

經過：骨架畫面以前常是另一份插滿佔位 `<div>` 的模板，條是方的、一樣長，和真版面對不齊。改成在真元素上切出文字條後，同一份標記載入中是骨架、載完就是內容；不支援 `@function` 的瀏覽器得把每條路徑手寫出來。
%% line-end %%

### 細節（不索引）
- 對手組：手工重現瀏覽器渲染
- 支援狀態：shape()：Baseline Newly available（2026-02-24 起），Supported by: Chrome 135, Edge 135, Firefox 148, Safari 18.4。@function（輔助，可手寫路徑取代）：Limited availability，Supported by: Chrome 139, Edge 139；Unsupported in: Firefox, Safari。line-clamp（輔助，有 `max-block-size` 退路）："not natively supported by any major browser yet."
- 戰報：部分改善（由支援狀態與退路推出）
- 槽判定：對手 有／解鎖 有
- 類型：新能力
- 發想（非指南原文）：以前骨架要另寫一份佔位模板、條形狀只能是方塊 → 現在無限捲動的商品列表或動態牆可以先用同一份卡片模板渲染下一頁的骨架，標題一條、內文三條長短不一，資料到了只填文字並拿掉 `aria-busy`。`@function` 目前僅 Chromium，其他瀏覽器要手寫路徑
- 變更紀錄：2026-12-09（v1.0.4）首次拆出

%% line-start id="mwg:skeleton:2" %%
## 載入提示寫進預先存在的空 `role="status"`，骨架本身對讀屏隱藏
- 做法：空的 `<p role="status">` 放在骨架容器外、先留在頁面上，骨架出現後才寫入文字；骨架容器同時加 `inert` 與 `aria-hidden="true"`；載入完成時三個屬性一起拿掉，並清空狀態文字
- 對手：狀態元素和文字一起插入時，live region 只播報「變動」，讀屏什麼都不唸（引用："Live regions announce changes only, so text that arrives together with the element is not announced."）
- 退路：不需要——指南未給支援資料，支援狀態不適用
- 解鎖：（缺）

經過：載入中的區塊和「載入中」訊息一起被插進頁面，讀屏使用者什麼都沒聽到，只覺得頁面卡住。先放一個空的狀態元素，再改它的文字，播報才會發生。
%% line-end %%

### 細節（不索引）
- 對手組：播報時機或可靠度出錯
- 支援狀態：role="status"、inert、aria-hidden：指南未給支援資料，記 不適用
- 戰報：勝（由支援狀態與退路推出）
- 槽判定：對手 有／解鎖 缺
- 類型：糾錯
- 變更紀錄：2026-12-09（v1.0.4）首次拆出

%% line-start id="mwg:skeleton:3" %%
## 重複的載入訊息補一個不換行空白，讓 VoiceOver 再唸一次
- 做法：每個狀態元素記住上一則訊息；新訊息和上一則相同時，在尾端加 ` `，讓文字不同但唸起來一樣
- 對手：同一區域的訊息和上一則相同時，VoiceOver 直接略過，即使中間清空過也一樣（引用："VoiceOver skips a message identical to the previous one from the same region, even if the region was emptied in between."）
- 退路：不需要——指南未給支援資料，支援狀態不適用
- 解鎖：（缺）

經過：第一次載入有唸「Loading」，翻到第二頁再載入就安靜了。補一個看不見、也不會被唸出的空白，訊息就算「變了」。
%% line-end %%

### 細節（不索引）
- 對手組：播報時機或可靠度出錯
- 支援狀態：指南未給支援資料，記 不適用
- 戰報：勝（由支援狀態與退路推出）
- 槽判定：對手 有／解鎖 缺
- 類型：糾錯
- 變更紀錄：2026-12-09（v1.0.4）首次拆出

%% line-start id="mwg:skeleton:4" %%
## 強制色彩模式下只對佔位元素設 `forced-color-adjust: none`，並用系統色
- 做法：`@media (forced-colors: active)` 裡把 `--skeleton-tone` 與 `--skeleton-highlight` 都設成 `GrayText`（不要微光），`forced-color-adjust: none` 只設在 `p`、`h2`、`li`、`a`、`input`、`button`、`img` 等佔位元素，不設在容器
- 對手：強制色彩取代文字與背景色，透明文字會露出、文字條與色塊的填色消失；若設在容器上，屬性繼承讓卡片自己的邊框與背景幾乎看不見（引用："It replaces text and background colors, so the transparent text would show and the bar and block fills would disappear."）
- 退路：不需要——指南未給支援資料，支援狀態不適用
- 解鎖：（缺）

經過：高對比模式下，骨架變成一堆散落的半成品文字、沒有任何色塊，看不出是在載入。只把佔位元素排除在強制色彩外並改用系統色，卡片外框仍照使用者的主題。
%% line-end %%

### 細節（不索引）
- 對手組：焦點或狀態指示消失
- 支援狀態：forced-color-adjust、系統色：指南未給支援資料，記 不適用
- 戰報：勝（由支援狀態與退路推出）
- 槽判定：對手 有／解鎖 缺
- 類型：糾錯
- 變更紀錄：2026-12-09（v1.0.4）首次拆出

%% line-start id="mwg:skeleton:5" %%
## 文字條的形狀先存進 `--bars`，再由 `clip-path: var(--bars)` 讀取
- 做法：在自訂屬性 `--bars` 裡寫 `shape(from 0 0, --skeleton-bar(…), …)`，`clip-path` 只寫 `var(--bars)`；不要直接在 `clip-path: shape()` 宣告裡呼叫 `--skeleton-bar()`
- 對手：直接在 `clip-path: shape()` 裡呼叫自訂函式，有些瀏覽器會丟掉其後的規則（引用："Do not call `--skeleton-bar()` directly inside a `clip-path: shape()` declaration: some browsers then discard the rules that follow it."）
- 退路：保住主要行為——不支援 `@function` 時把每條手寫成 `shape()` 子路徑，形狀相同只是較冗長
- 解鎖：（缺）

經過：寫法看起來更直接，結果後面的骨架規則整批失效，卡片一半有骨架一半沒有。先放進自訂屬性再讀，不認得的瀏覽器最多只丟掉 `--bars` 的值。
%% line-end %%

### 細節（不索引）
- 對手組：不認得的語法讓整條規則失效
- 支援狀態：@function：Limited availability，Supported by: Chrome 139, Edge 139；Unsupported in: Firefox, Safari
- 戰報：部分改善（由支援狀態與退路推出）
- 槽判定：對手 有／解鎖 缺
- 類型：糾錯
- 變更紀錄：2026-12-09（v1.0.4）首次拆出

%% line-start id="mwg:skeleton:6" %%
## 骨架圖片用 `object-position` 長度值把畫面推出框外，不用 `content: linear-gradient()`
- 做法：真實的 `<img>`、`<video>`、`<canvas>` 填 `--skeleton-tone`，以 `aspect-ratio` 加確定的 `inline-size` 預留空間，`object-position: -9999px 0` 把畫面推出框外被裁掉；骨架裡的 `<video>` 拿掉 `controls`
- 對手：用 `content: linear-gradient()` 蓋掉圖片不具互通性，`<video>`、`<canvas>` 上也無效；`object-position` 用百分比則畫面根本不會移出框（引用："DO NOT use `content: linear-gradient()` to remove the picture: it is not interoperable and does not work on `<video>` or `<canvas>`."）
- 退路：不需要——指南未給支援資料，支援狀態不適用
- 解鎖：（缺）

經過：在自己的瀏覽器裡圖片骨架很正常，換個瀏覽器或換成影片就露出真畫面。改用長度值的 `object-position`，三種媒體元素都能用同一招，但行內 `<svg>` 兩招都不行。
%% line-end %%

### 細節（不索引）
- 對手組：押注不會普及的功能
- 支援狀態：object-position、aspect-ratio：指南未給支援資料，記 不適用
- 戰報：勝（由支援狀態與退路推出）
- 槽判定：對手 有／解鎖 缺
- 類型：糾錯
- 變更紀錄：2026-12-09（v1.0.4）首次拆出

%% line-start id="mwg:skeleton:7" %%
## 按鈕與輸入框保留自己的形狀只換填色，卡內項目用 `visibility: hidden`，真內容到時不位移
- 做法：`button`、`input`、徽章、晶片保留原本的尺寸、padding、邊框寬度與圓角，只把文字、邊框色設透明並填 `--skeleton-tone`；標記裡放具代表性的標籤讓控制項取得自然尺寸；要精簡內容時，整張卡用 `display: none`，卡內項目用 `visibility: hidden`
- 對手：把控制項換成文字條或給固定高度，真的控制項出現時版面跟著位移（引用："DO NOT replace them with text bars or give them a fixed block size, which would shift the layout when the real control arrives."）
- 退路：不需要——指南未給支援資料，支援狀態不適用
- 解鎖：（缺）

經過：骨架上的按鈕是一條細細的灰條，資料一到變成真按鈕，整張卡往下跳。讓控制項保持原本的盒子、只換填色，載入前後高度一致。
%% line-end %%

### 細節（不索引）
- 對手組：版面意外溢出或位移
- 支援狀態：指南未給支援資料，記 不適用
- 戰報：勝（由支援狀態與退路推出）
- 槽判定：對手 有／解鎖 缺
- 類型：糾錯
- 變更紀錄：2026-12-09（v1.0.4）首次拆出

%% line-start id="mwg:skeleton:8" %%
## 微光動畫畫在每個佔位自己的背景上，不動 `clip-path` 或可見度
- 做法：`background-color` 保留 tone，`background-image` 用 110° 的 `linear-gradient`（透明 → `--skeleton-highlight` → 透明），`background-attachment: fixed` 讓所有形狀同步掃過，約 1.8 秒線性無限動 `background-position`；列表項目畫在 `li::after` 上；只在 `prefers-reduced-motion: no-preference` 下套用
- 對手：拿 `clip-path` 形狀或文字條的可見度做動畫，畫面會閃爍（引用："DO NOT animate the `clip-path` shape or the bars' visibility: it flashes."）
- 退路：不需要——指南未給支援資料，支援狀態不適用
- 解鎖：（缺）

經過：想讓骨架「動起來」表示還在載入，直接讓條忽隱忽現，結果整片在閃。改成移動背景漸層，形狀不動、只有光掃過；但 `fixed` 讓掃光以視窗為尺度，小區塊要縮短週期。
%% line-end %%

### 細節（不索引）
- 對手組：互動中畫面抖動
- 支援狀態：指南未給支援資料，記 不適用
- 戰報：勝（由支援狀態與退路推出）
- 槽判定：對手 有／解鎖 缺
- 類型：糾錯
- 另有 5 個糾錯提醒未拆：顏色在 `oklab` 而非 `srgb` 混合（"which blends unevenly"）；微光不要用 `mix-blend-mode`（假設是淺色表面）；條高不要只用 `lh` 或固定值；`line-clamp` 本身不保留高度，要搭 `min-block-size`；不要依賴只為骨架存在的 `<figure>` 等標記
- 變更紀錄：2026-12-09（v1.0.4）首次拆出
