---
guide: custom-ml-model-inference
category: performance
upstream: https://github.com/GoogleChrome/modern-web-guidance/blob/main/skills/modern-web-guidance/guides/performance/custom-ml-model-inference.md
first_seen: 2026-12-02（v1.0.3）
license: CC-BY-4.0（上游指南）
---

# 在瀏覽器裡跑自訂機器學習模型

%% line-start id="mwg:custom-ml-model-inference" %%
## 用 WebGPU compute shader 在瀏覽器裡跑自家模型權重，資料留在裝置上
- 做法：分類頭、小型多層感知器這類只用到少數運算子的模型，自己寫 WGSL compute shader（例如算 `output = ReLU(W · x + b)` 的 dense layer）；有 `shader-f16` 時權重以 `f16` 儲存、以 `f32` 累加；權重在使用者第一次用到功能時才下載並存進 Cache API，推論放在 module Worker 裡。大型標準架構改用有 WebGPU 後端的 ML runtime
- 對手：（缺）指南只說在瀏覽器跑自家權重的好處，沒說送伺服器推論在哪個時刻出問題（引用："Running your own model weights in the browser keeps user data on the device and removes server inference costs."）
- 退路：保住主要行為——退回 Worker 裡的 CPU（大模型用 Wasm SIMD）跑同樣的層，結果相當，失去 GPU 加速
- 解鎖：自己訓練的模型或模型層可以在使用者裝置的 GPU 上推論，資料不出裝置、沒有伺服器推論費用

經過：內建 AI 只涵蓋摘要、翻譯、語言偵測與通用提示，自己訓練的分類器過去只能放在伺服器上跑。現在把權重存成 `f16` 上傳到 GPU buffer，一個 dense layer 一支 shader 就能在本機推論，第二次造訪也不必重新下載。沒有 WebGPU 的瀏覽器（Firefox）退回 CPU，仍算得出結果；運算子很多的模型，指南建議交給現成 runtime，不要自己寫每個 kernel。
%% line-end %%

### 細節（不索引）
- 對手組：得送雲端或載大型函式庫
- 支援狀態：WebGPU：Limited。"Browser support for WebGPU: Limited availability. Supported by: Chrome 144 (Jan 2026), Edge 144 (Jan 2026), and Safari 26 (Sep 2025). Unsupported in: Firefox."；Float16Array：Newly（2025-04-04）；JavaScript modules in workers：Widely
- 戰報：部分改善（由支援狀態與退路推出）
- 槽判定：對手 缺／解鎖 有
- 類型：新能力
- 發想（非指南原文）：以前想要「依我自己的標籤自動分類」的功能，就得把內容送到伺服器跑自訓模型 → 現在筆記或相簿 app 可以在本機用 embeddings 加自訓分類頭，離線也能自動貼標籤，內容不離開裝置。Firefox 目前退回 CPU，較慢
- 變更紀錄：2026-12-02（v1.0.3）首次拆出

%% line-start id="mwg:custom-ml-model-inference:2" %%
## 每次送出都包進 validation error scope，GPU 出錯就改走 CPU，不吃下歸零的結果
- 做法：建立 buffer 與 bind group 時包 `'out-of-memory'` 與 `'validation'` error scope；每次推論的 `encoder.finish()` 與 `submit()` 包 `'validation'` scope，`popErrorScope()` 回報錯誤就丟掉結果、切到 CPU；另外監聽 `uncapturederror` 與 `device.lost`，`useFallback()` 要能安全地重複呼叫
- 對手：大多數 WebGPU 呼叫出錯時不丟例外，只回傳悄悄失效的物件；無效的送出被丟掉，`mapAsync()` 仍以歸零或舊的資料完成，呼叫端永遠不會切到 CPU 退路（引用："Otherwise `mapAsync()` resolves with zeroed or stale data, and the caller never switches to the CPU fallback."）
- 退路：保住主要行為——偵測到錯誤或裝置遺失就改在 CPU 上推論，結果照樣產生，只是較慢
- 解鎖：（缺）

經過：`'gpu' in navigator` 為真、裝置也建好了，某次 dispatch 卻因驗證錯誤被整批丟掉，畫面上出現一排全是 0 的分數，程式沒有任何例外可接。把每次送出包進 error scope，錯了就整條改走 CPU。偵測通過不代表能跑，這件事只能在每一步自己檢查。
%% line-end %%

### 細節（不索引）
- 對手組：功能偵測不可靠
- 支援狀態：WebGPU：Limited（Chrome 144、Edge 144、Safari 26；Firefox 不支援）
- 戰報：部分改善（由支援狀態與退路推出）
- 槽判定：對手 有／解鎖 缺
- 類型：糾錯
- 註：「Handle GPU errors and device loss」一段在 `data-parallel-computation`、`large-scene-rendering` 逐字重複，只在這裡拆一次；指南原文的總述是 "GPU setup and execution can fail after detection succeeds."
- 變更紀錄：2026-12-02（v1.0.3）首次拆出

%% line-start id="mwg:custom-ml-model-inference:3" %%
## 只在支援時請求 `shader-f16`，奇數長度的 `f16` 陣列補一格
- 做法：先看 `adapter.features.has('shader-f16')` 再放進 `requiredFeatures`；不支援時 shader 改用 `alias wtype = f32;` 並上傳 `f32`；`f16` 陣列長度是奇數時補一個元素，讓 `writeBuffer()` 的位元組數是 4 的倍數；目標瀏覽器沒有 `Float16Array` 時改轉成 `Uint16Array` 位元
- 對手：請求不支援的 feature 會讓 `requestDevice()` 直接 reject；奇數長度的 `f16` 資料不是 4 位元組的倍數，`writeBuffer()` 丟出 `OperationError`（引用："`device.queue.writeBuffer()` throws an `OperationError` when the number of bytes to write isn't a multiple of 4, which is why `f16` data needs padding."）
- 退路：保住主要行為——沒有 `shader-f16` 時改用 `f32` 權重，推論照跑，失去減半的記憶體與下載量
- 解鎖：（缺）

經過：開發機的 GPU 支援 `f16`，一路順利；換到不支援的裝置，`requestDevice()` 一 reject，整個 GPU 路徑就沒了。另一個坑是 `f16` 每個值 2 位元組，長度剛好是奇數的偏置向量一寫入就丟例外。先查 feature、再補齊長度，兩種精度共用同一支 shader。
%% line-end %%

### 細節（不索引）
- 對手組：參數或格式用錯就丟例外
- 支援狀態：WebGPU：Limited（Chrome 144、Edge 144、Safari 26；Firefox 不支援）；Float16Array：Newly（2025-04-04），Supported by: Chrome 135, Edge 135, Firefox 129, Safari 18.2
- 戰報：部分改善（由支援狀態與退路推出）
- 槽判定：對手 有／解鎖 缺
- 類型：糾錯
- 另有 5 個糾錯提醒未拆：上百個 `f16` 相加會失準，長的總和用 `f32` 累加；每建一個裝置都要重新 `requestAdapter()`（一個 adapter 只能建一個裝置）；只請求用得到的 feature 與 limit（同 `data-parallel-computation`）；權重依功能是否常用選擇按需或提早下載，並存進 Cache API；Worker 裡一次只跑一個推論，staging buffer 不能同時 map 兩次
- 變更紀錄：2026-12-02（v1.0.3）首次拆出
