---
guide: data-parallel-computation
category: performance
upstream: https://github.com/GoogleChrome/modern-web-guidance/blob/main/skills/modern-web-guidance/guides/performance/data-parallel-computation.md
first_seen: 2026-12-02（v1.0.3）
license: CC-BY-4.0（上游指南）
---

# 在 GPU 上跑平行運算

%% line-start id="mwg:data-parallel-computation" %%
## 用 WebGPU compute shader 把大量數值運算分給數千個 GPU 執行緒
- 做法：物理模擬、矩陣乘法、Monte Carlo 抽樣、影像大小的網格這類「每個值要算很多」的工作寫成 compute shader，每個 invocation 算一個輸出；一維資料的 workgroup 從 64 開始、二維用 8×8 或 16×16；裝置、pipeline、buffer、bind group 建一次重複使用；建立裝置、上傳與讀回都放在 module Worker 裡
- 對手：每一步要處理幾十萬個值時，JavaScript 迴圈會卡住渲染，改用 Web Worker 也受限於 CPU 核心數（引用："a JavaScript loop blocks rendering, and even Web Workers are limited by the number of CPU cores."）
- 退路：保住主要行為——退回 Worker 裡的 CPU 迴圈或 Wasm SIMD，算得出結果，大資料時較慢
- 解鎖：同一個計算能同時在數千個 GPU 執行緒上平行跑，不再受 CPU 核心數限制

經過：彈簧、粒子這類模擬一次要推進幾十萬個值，放在主執行緒就掉幀，搬進 Worker 也只多出幾個核心。改成 compute shader 後，每個值由一個 GPU 執行緒負責，Worker 只管送資料和收結果。結果和 CPU 版只在浮點誤差內相同，不保證逐位元一致；Firefox 仍走 CPU。
%% line-end %%

### 細節（不索引）
- 對手組：主執行緒被重活卡住
- 支援狀態：WebGPU：Limited。"Browser support for WebGPU: Limited availability. Supported by: Chrome 144 (Jan 2026), Edge 144 (Jan 2026), and Safari 26 (Sep 2025). Unsupported in: Firefox."；JavaScript modules in workers：Widely；Fixed-width SIMD (WebAssembly)：Widely
- 戰報：部分改善（由支援狀態與退路推出）
- 槽判定：對手 有／解鎖 有
- 類型：新能力
- 發想（非指南原文）：以前瀏覽器裡的模擬只能用幾千個粒子，或拖一下參數就要等 → 現在可以做拖滑桿即時重算的物理教學沙盒、幾百萬次抽樣的 Monte Carlo 風險試算器。Firefox 目前退回 CPU，大資料時明顯較慢
- 變更紀錄：2026-12-02（v1.0.3）首次拆出

%% line-start id="mwg:data-parallel-computation:2" %%
## 輕量運算留在 CPU；用 GPU 時資料留在 GPU 上，只讀回需要的值
- 做法：逐元素的輕量工作（縮放、正規化陣列）、小資料、每一步都要拿結果的計算，留在 Worker（可加 Wasm SIMD）；兩條路都用實際資料量量過再選；選了 GPU 就讓資料跨迭代留在 GPU 上，只讀回摘要；要把粒子畫出來時，替同一個 storage buffer 加上 `GPUBufferUsage.VERTEX` 直接拿去畫，不讀回
- 對手：把資料複製到 GPU 再讀回有固定成本，可能比整個計算在 CPU 上跑完還久（引用："Copying data to the GPU and reading it back has a fixed cost that can exceed the time the calculation takes on the CPU."）
- 退路：保住主要行為——不支援 WebGPU 時整段在 Worker 的 CPU 上算，沒有往返成本，大資料時較慢
- 解鎖：（缺）

經過：把一個陣列乘以 2 搬上 GPU，量起來反而比 CPU 慢，因為時間都花在上傳和讀回。GPU 適合每個值要算很多、結果能留在 GPU 上的工作；每一步都要讀回的計算，留在 CPU 比較划算。
%% line-end %%

### 細節（不索引）
- 對手組：邊界往返吃掉效能
- 支援狀態：WebGPU：Limited（Chrome 144、Edge 144、Safari 26；Firefox 不支援）
- 戰報：部分改善（由支援狀態與退路推出）
- 槽判定：對手 有／解鎖 缺
- 類型：糾錯
- 變更紀錄：2026-12-02（v1.0.3）首次拆出

%% line-start id="mwg:data-parallel-computation:3" %%
## 一律用二維 dispatch，元素超過約 419 萬個也不會驗證失敗
- 做法：把需要的 workgroup 數拆成 `[groupsX, groupsY]`，`groupsX` 不超過 `device.limits.maxComputeWorkgroupsPerDimension`；shader 用 `id.x + id.y * groups.x * WORKGROUP_SIZE` 算索引，並跳過超出 `params.count` 的 invocation（最後一個 workgroup 通常不滿）
- 對手：單一維度最多 65,535 個 workgroup，workgroup 大小 64 時約涵蓋 419 萬個元素，超過的一維 dispatch 是驗證錯誤（引用："A single dispatch dimension allows at most 65,535 workgroups (`maxComputeWorkgroupsPerDimension`), which covers about 4.19 million elements at a workgroup size of 64. A larger 1D dispatch is a validation error."）
- 退路：保住主要行為——不支援 WebGPU 時改用 CPU 計算，沒有 dispatch 上限，只是較慢
- 解鎖：（缺）

經過：測試資料一百萬筆時一切正常，正式資料一超過四百多萬筆，一維 dispatch 就成了驗證錯誤，沒包 error scope 的話只會拿到舊的結果。從一開始就用二維 dispatch，任何元素數都涵蓋得到。
%% line-end %%

### 細節（不索引）
- 對手組：參數或格式用錯就丟例外
- 支援狀態：WebGPU：Limited（Chrome 144、Edge 144、Safari 26；Firefox 不支援）
- 戰報：部分改善（由支援狀態與退路推出）
- 槽判定：對手 有／解鎖 缺
- 類型：糾錯
- 另有 5 個糾錯提醒未拆：只請求用得到的 feature 與 limit，否則驗證錯誤取決於開發機的上限；workgroup 總數超過 256 要另外請求更高的 limit；`MAP_READ` 的 buffer 只能再加 `COPY_DST`，要另建 staging buffer，且同一個 staging buffer 不能同時 map 兩次（連續讀回要輪流用兩個以上）；`unmap()` 會讓映射範圍失效，要先複製；元素數改變時要重建 buffer、bind group 與 `params.count`
- 註：「Handle GPU errors and device loss」一段與 `custom-ml-model-inference` 逐字相同，已拆成 `mwg:custom-ml-model-inference:2`，這裡不重拆
- 變更紀錄：2026-12-02（v1.0.3）首次拆出
