---
guide: large-scene-rendering
category: performance
upstream: https://github.com/GoogleChrome/modern-web-guidance/blob/main/skills/modern-web-guidance/guides/performance/large-scene-rendering.md
first_seen: 2026-12-02（v1.0.3）
license: CC-BY-4.0（上游指南）
---

# 繪製有數千個不同物件的場景

%% line-start id="mwg:large-scene-rendering" %%
## 用 render bundle 把數千次 draw call 錄一次，每幀一個呼叫重播
- 做法：場景物件依 pipeline、mesh 排序，用 `GPURenderBundleEncoder` 在動畫迴圈外錄一次（pipeline、bind group、vertex buffer 都在 bundle 裡設）；每幀只用 `writeBuffer()` 寫入變動的變換、顏色與相機矩陣，再 `renderPass.executeBundles([bundle])`；只有物件增減或換 mesh／pipeline／bind group、用到的資源被替換、render pass 格式改變、裝置遺失時才重錄，不要每幀建 bundle encoder。同一 mesh 的多個複本用一次 `draw(vertexCount, instanceCount)` 錄在 bundle 裡
- 對手：每個物件各一次 draw call 時，每幀 `requestAnimationFrame` 都從 JavaScript 發出數千次呼叫，GPU 明明畫得動，主執行緒卻一直忙（引用："issuing thousands of `setPipeline()`, `setBindGroup()`, `setVertexBuffer()`, and `draw()` calls from JavaScript on every `requestAnimationFrame` keeps the main thread busy, even when the GPU can easily draw the geometry."）
- 退路：失去主要好處——退回 WebGL 2，沒有 render bundle，每幀又由 JS 逐一發出 draw call
- 解鎖：數千個網格、材質各不相同的物件，錄製並驗證一次後，每幀一個呼叫就能整批重畫

經過：CAD 組合件有幾千個零件，各有材質，WebGL 2 每幀都要由 JavaScript 重新發出並讓瀏覽器重新驗證每一次 draw call，零件一多就掉幀。render bundle 把這串命令錄好、驗證一次，之後每幀只重播，變換與顏色照樣能每幀改。GPU 該畫的還是要畫，實際省多少要自己量。
%% line-end %%

### 細節（不索引）
- 對手組：主執行緒被重活卡住
- 支援狀態：WebGPU：Limited。"Browser support for WebGPU: Limited availability. Supported by: Chrome 144 (Jan 2026), Edge 144 (Jan 2026), and Safari 26 (Sep 2025). Unsupported in: Firefox."
- 戰報：僵持（由支援狀態與退路推出）
- 槽判定：對手 有／解鎖 有
- 類型：新能力
- 發想（非指南原文）：以前網頁版 CAD 檢視器或圖層很多的設計工具，物件數一上千就卡 → 現在可以做在瀏覽器裡打開整台機器組合件、可即時改色與選取的零件檢視器。Firefox 退回 WebGL 2，要靠合併 mesh、依材質排序減少呼叫
- 變更紀錄：2026-12-02（v1.0.3）首次拆出

%% line-start id="mwg:large-scene-rendering:2" %%
## 用 compute shader 在 GPU 上做視錐剔除，再以間接繪製只畫看得到的物件
- 做法：compute shader 拿每個物件的包圍球對相機的六個視錐平面測試，可見的以 `atomicAdd` 寫進 visible 清單並累加 `instanceCount`；`drawIndexedIndirect()` 從同一個 buffer（`INDIRECT | STORAGE | COPY_DST`）讀數量，錄在 render bundle 裡；每幀只寫入新的視錐平面、把 `instanceCount` 歸零、跑 compute pass，再重播 bundle。每個 mesh 各一個間接繪製，`firstInstance` 保持 0
- 對手：WebGL 2 沒有 compute shader 和間接繪製，畫哪些物件只能由 CPU 決定（引用："WebGL 2 has no compute shaders or indirect draws, so the CPU has to decide what to draw."）
- 退路：失去主要好處——退回 CPU 剔除（例如包圍體階層），可用 `OffscreenCanvas` 移到 worker，判斷又回到 CPU
- 解鎖：相機每幀移動時，由 GPU 決定哪些物件可見、畫幾個，JavaScript 不必逐一檢查物件

經過：城市、地形或點雲場景裡，相機一移動，可見的物件就換一批；以前每幀都得在 JavaScript 裡把所有物件跑一遍再決定要畫什麼。現在測試與計數都在 GPU 上完成，draw 命令每幀都一樣，可以整段錄進 bundle。核心 WebGPU 沒有 multi-draw-indirect，mesh 種類多時仍要一個 mesh 一個間接繪製。
%% line-end %%

### 細節（不索引）
- 對手組：主執行緒被重活卡住
- 支援狀態：WebGPU：Limited（Chrome 144、Edge 144、Safari 26；Firefox 不支援）
- 戰報：僵持（由支援狀態與退路推出）
- 槽判定：對手 有／解鎖 有
- 類型：新能力
- 發想（非指南原文）：以前網頁上的 3D 城市或點雲只能靠降低物件數或分塊載入撐住 → 現在可以做相機自由飛行的城市模型、工地點雲巡檢頁，看得到的才畫。Firefox 退回 CPU 剔除，要配 worker 才不卡主執行緒
- 變更紀錄：2026-12-02（v1.0.3）首次拆出

%% line-start id="mwg:large-scene-rendering:3" %%
## 用 compute shader 每幀更新實例資料，instanced draw 直接讀同一個 buffer
- 做法：粒子模擬、群眾動畫這類每幀都在變的實例，由 compute shader 更新 storage buffer 裡每個實例的資料，instanced draw 透過 `@builtin(instance_index)` 直接讀這個 buffer，資料不經過 JavaScript
- 對手：WebGL 2 只能繞路，例如 transform feedback 或在貼圖之間複製資料，不然就在 JavaScript 裡更新、每幀重新上傳（引用："WebGL 2 needs workarounds, such as transform feedback or copying data between textures, or updates the data in JavaScript and uploads it every frame."）
- 退路：失去主要好處——退回 JS 每幀算好以 `gl.bufferSubData()` 上傳，或用 transform feedback 繞路
- 解鎖：粒子或群眾的每個實例由 GPU 每幀更新，並直接拿來畫，不必經過 JavaScript 上傳

經過：一群會走動的人或幾萬顆粒子，以前每幀在 JavaScript 算新位置再整塊上傳，或把資料塞進貼圖來回複製。現在計算和繪製共用同一個 storage buffer，資料一直留在 GPU 上。資料若是靜態或由 JavaScript 更新，指南說 WebGPU 並不會比 WebGL 2 的 instancing 快。
%% line-end %%

### 細節（不索引）
- 對手組：主執行緒被重活卡住
- 支援狀態：WebGPU：Limited（Chrome 144、Edge 144、Safari 26；Firefox 不支援）
- 戰報：僵持（由支援狀態與退路推出）
- 槽判定：對手 有／解鎖 有
- 類型：新能力
- 發想（非指南原文）：以前網頁上的大量粒子或群眾動畫，數量受限於每幀 JavaScript 能算多少 → 現在可以做每個點代表一筆交易、一位乘客的流動動畫，幾萬個點各自依規則移動。Firefox 退回 JS 更新，數量要降
- 與 `mwg:data-parallel-computation:2` 呼應：那份指南也說模擬結果可加 `GPUBufferUsage.VERTEX` 直接拿去畫、不讀回
- 變更紀錄：2026-12-02（v1.0.3）首次拆出

%% line-start id="mwg:large-scene-rendering:4" %%
## 先建好 pipeline 和 buffer 再拿 WebGPU context，失敗時換新 canvas 給退路
- 做法：pipeline、buffer、bind group 都建立成功後，才 `canvas.getContext('webgpu')`；已經拿過 WebGPU context 的 canvas 要改用退路時，換一個新的 `<canvas>`；裝置遺失後建新裝置時，pipeline、buffer、bind group 全部重建，bundle 也重錄
- 對手：canvas 一旦拿過 WebGPU context，`getContext('webgl2')` 和 `getContext('2d')` 都回傳 `null`，退路渲染器用不了這塊 canvas（引用："A canvas that already has a WebGPU context returns `null` from `getContext('webgl2')` and `getContext('2d')`, so the fallback renderer can't use it"）
- 退路：保住主要行為——換新 canvas 用 WebGL 2 畫，場景照樣顯示，大場景幀率較低
- 解鎖：（缺）

經過：程式一開頭就拿了 WebGPU context，接著建 pipeline 失敗，想改用 WebGL 2 畫，`getContext('webgl2')` 卻回傳 `null`，頁面卡在載入中。把拿 context 延到最後，或乾脆換一塊新 canvas，退路才接得上。bundle 綁定錄製它的裝置，換裝置也要重錄。
%% line-end %%

### 細節（不索引）
- 對手組：生命週期假設錯
- 支援狀態：WebGPU：Limited（Chrome 144、Edge 144、Safari 26；Firefox 不支援）
- 戰報：部分改善（由支援狀態與退路推出）
- 槽判定：對手 有／解鎖 缺
- 類型：糾錯
- 另有 7 個糾錯提醒未拆：bundle encoder 的 `colorFormats`、`depthStencilFormat`、`sampleCount`（及唯讀深度／模板）要和 render pass 一致，否則 `executeBundles()` 驗證失敗；bundle 不繼承 render pass 的狀態，`executeBundles()` 之後的一般 draw 要重設狀態；`layout: 'auto'` 的 bind group 不能跨 pipeline 共用；vertex shader 不能用可寫的 storage buffer；`firstInstance` 非 0 需要 `indirect-first-instance`；同一 mesh 的多個複本 WebGPU 並不比 WebGL 2 快；canvas 要有文字替代並在 `prefers-reduced-motion: reduce` 時停止連續動畫
- 註：建立裝置與「Handle GPU errors and device loss」兩段與另兩份 GPU 指南逐字相同，錯誤處理已拆成 `mwg:custom-ml-model-inference:2`
- 變更紀錄：2026-12-02（v1.0.3）首次拆出
