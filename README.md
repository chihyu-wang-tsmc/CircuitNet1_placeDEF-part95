# CircuitNet1_placeDEF-part95（CircuitNet 1.0 place 後的 DEF，第 95／105 個）

這個 repo 放：DEF-place-17（`part20`–`part29`），約 514 MB。

CircuitNet 1.0 place 後的 DEF 共 21 包、53,070,423,292 bytes，分成 105 個 repo，每個約 0.5 GB。要用某一包，放它的 repo 都要下載，對照表在下面。總索引在 [eda-benchmarks](https://github.com/chihyu-wang-tsmc/eda-benchmarks)。壅塞和 DRC 預測用的子集在 [CircuitNet1_benchmarks](https://github.com/chihyu-wang-tsmc/CircuitNet1_benchmarks-part1)，讀 DEF 要用的 28nm LEF（`CircuitNet-N28/raw_data/LEF&DEF/circuitnet.lef`）也在那裡的 part1。

## 來源

CircuitNet 官方下載頁連結的 [Google Drive 資料夾](https://drive.google.com/drive/folders/1GjW-1LBx1563bg3pHQGvhcEyK2A9sYUB)，其中的 `CircuitNet-N28/raw_data/LEF&DEF/place-DEF/` 和上層的 `LICENSE`。程式碼和說明在 [circuitnet/CircuitNet](https://github.com/circuitnet/CircuitNet) 和[官網](https://circuitnet.github.io/)。2026 年 12 月 8 日起分批下載，內容沒有修改。原始檔案的下載配額已滿，所以先用 Google Drive 複製到維護者的雲端硬碟，再從副本下載。Google Drive 不提供雜湊值，所以每包都核對了位元組數，並用 `gzip -t` 檢查完整性；`SHA256SUMS` 是下載時算的。

授權：BSD-3-Clause（Google Drive 上的 `LICENSE`，原文照收）。

CircuitNet 1.0 是 IEEE TCAD 2023 論文 [CircuitNet: An Open-Source Dataset for Machine Learning in VLSI CAD Applications with Improved Domain-Specific Evaluation Metric and Learning Strategies](https://ieeexplore.ieee.org/document/10158384) 的資料集，官方名稱是 CircuitNet-N28：用商用 EDA 工具和 28nm 製程跑出 10,242 個佈局樣本，來自 6 個 RISC-V 設計變體（RISCY-a／b、RISCY-FPU-a／b、zero-riscy-a／b）。

## 內容

Google Drive 上 `LEF&DEF/README.md` 的說明：每個 tar 檔有 500 個 DEF，可以分開解壓；LEF 和 DEF 裡部分名稱和數值因保密協議（NDA）處理過。

每包是 gzip 壓縮的 tar，解開後是 `DEF/` 資料夾，每個樣本一個 `.def.gz`（DEF 本身也用 gzip 壓過），檔名是樣本編號、設計和流程參數，例如 `DEF/1-RISCY-a-1-c2-u0.7-m1-p1-f0.def.gz`。

| 檔案（`CircuitNet-N28/raw_data/LEF&DEF/place-DEF/` 底下） | 大小（bytes） | 分割檔數 | 放在 |
|---|---|---|---|
| `DEF-place-0.tar.gz` | 2,862,687,448 | 56 | [part1](https://github.com/chihyu-wang-tsmc/CircuitNet1_placeDEF-part1)～[part6](https://github.com/chihyu-wang-tsmc/CircuitNet1_placeDEF-part6) |
| `DEF-place-1.tar.gz` | 2,708,944,997 | 53 | [part6](https://github.com/chihyu-wang-tsmc/CircuitNet1_placeDEF-part6)～[part11](https://github.com/chihyu-wang-tsmc/CircuitNet1_placeDEF-part11) |
| `DEF-place-2.tar.gz` | 2,637,075,803 | 52 | [part11](https://github.com/chihyu-wang-tsmc/CircuitNet1_placeDEF-part11)～[part17](https://github.com/chihyu-wang-tsmc/CircuitNet1_placeDEF-part17) |
| `DEF-place-3.tar.gz` | 2,972,903,959 | 58 | [part17](https://github.com/chihyu-wang-tsmc/CircuitNet1_placeDEF-part17)～[part22](https://github.com/chihyu-wang-tsmc/CircuitNet1_placeDEF-part22) |
| `DEF-place-4.tar.gz` | 1,827,221,383 | 36 | [part22](https://github.com/chihyu-wang-tsmc/CircuitNet1_placeDEF-part22)～[part26](https://github.com/chihyu-wang-tsmc/CircuitNet1_placeDEF-part26) |
| `DEF-place-5.tar.gz` | 1,801,203,428 | 36 | [part26](https://github.com/chihyu-wang-tsmc/CircuitNet1_placeDEF-part26)～[part30](https://github.com/chihyu-wang-tsmc/CircuitNet1_placeDEF-part30) |
| `DEF-place-6.tar.gz` | 1,794,980,910 | 35 | [part30](https://github.com/chihyu-wang-tsmc/CircuitNet1_placeDEF-part30)～[part33](https://github.com/chihyu-wang-tsmc/CircuitNet1_placeDEF-part33) |
| `DEF-place-7.tar.gz` | 2,338,471,782 | 46 | [part33](https://github.com/chihyu-wang-tsmc/CircuitNet1_placeDEF-part33)～[part38](https://github.com/chihyu-wang-tsmc/CircuitNet1_placeDEF-part38) |
| `DEF-place-8.tar.gz` | 3,932,411,247 | 77 | [part38](https://github.com/chihyu-wang-tsmc/CircuitNet1_placeDEF-part38)～[part45](https://github.com/chihyu-wang-tsmc/CircuitNet1_placeDEF-part45) |
| `DEF-place-9.tar.gz` | 4,015,056,378 | 79 | [part45](https://github.com/chihyu-wang-tsmc/CircuitNet1_placeDEF-part45)～[part53](https://github.com/chihyu-wang-tsmc/CircuitNet1_placeDEF-part53) |
| `DEF-place-10.tar.gz` | 4,089,361,299 | 80 | [part53](https://github.com/chihyu-wang-tsmc/CircuitNet1_placeDEF-part53)～[part61](https://github.com/chihyu-wang-tsmc/CircuitNet1_placeDEF-part61) |
| `DEF-place-11.tar.gz` | 3,619,504,326 | 71 | [part61](https://github.com/chihyu-wang-tsmc/CircuitNet1_placeDEF-part61)～[part68](https://github.com/chihyu-wang-tsmc/CircuitNet1_placeDEF-part68) |
| `DEF-place-12.tar.gz` | 2,729,301,137 | 54 | [part68](https://github.com/chihyu-wang-tsmc/CircuitNet1_placeDEF-part68)～[part74](https://github.com/chihyu-wang-tsmc/CircuitNet1_placeDEF-part74) |
| `DEF-place-13.tar.gz` | 2,762,699,933 | 54 | [part74](https://github.com/chihyu-wang-tsmc/CircuitNet1_placeDEF-part74)～[part79](https://github.com/chihyu-wang-tsmc/CircuitNet1_placeDEF-part79) |
| `DEF-place-14.tar.gz` | 2,282,919,521 | 45 | [part79](https://github.com/chihyu-wang-tsmc/CircuitNet1_placeDEF-part79)～[part84](https://github.com/chihyu-wang-tsmc/CircuitNet1_placeDEF-part84) |
| `DEF-place-15.tar.gz` | 2,203,345,969 | 43 | [part84](https://github.com/chihyu-wang-tsmc/CircuitNet1_placeDEF-part84)～[part88](https://github.com/chihyu-wang-tsmc/CircuitNet1_placeDEF-part88) |
| `DEF-place-16.tar.gz` | 2,268,231,383 | 45 | [part88](https://github.com/chihyu-wang-tsmc/CircuitNet1_placeDEF-part88)～[part92](https://github.com/chihyu-wang-tsmc/CircuitNet1_placeDEF-part92) |
| `DEF-place-17.tar.gz` | 2,311,087,924 | 45 | [part93](https://github.com/chihyu-wang-tsmc/CircuitNet1_placeDEF-part93)～[part97](https://github.com/chihyu-wang-tsmc/CircuitNet1_placeDEF-part97) |
| `DEF-place-18.tar.gz` | 1,860,189,119 | 37 | [part97](https://github.com/chihyu-wang-tsmc/CircuitNet1_placeDEF-part97)～[part101](https://github.com/chihyu-wang-tsmc/CircuitNet1_placeDEF-part101) |
| `DEF-place-19.tar.gz` | 1,172,225,248 | 23 | [part101](https://github.com/chihyu-wang-tsmc/CircuitNet1_placeDEF-part101)～[part103](https://github.com/chihyu-wang-tsmc/CircuitNet1_placeDEF-part103) |
| `DEF-place-20.tar.gz` | 880,600,098 | 18 | [part103](https://github.com/chihyu-wang-tsmc/CircuitNet1_placeDEF-part103)～[part105](https://github.com/chihyu-wang-tsmc/CircuitNet1_placeDEF-part105) |

每包都切成 49 MiB 的分割檔（`檔名.part00`、`.part01`……），編號跨 repo 連續，路徑和 Google Drive 相同。每個 repo 另外都有：

- `LICENSE`：BSD-3-Clause 原文。
- `MANIFEST.tsv`：21 包的路徑、大小、分割檔數、存放位置和原始 Google Drive 檔案 ID。`stored_as` 的 `part1:00-09` 表示 part1 放 `part00`–`part09`。
- `SHA256SUMS`：這個 repo 放的那幾包，合併後的 SHA-256。

route 後的 DEF（`route-DEF/`，21 包，117,076,529,938 bytes）沒有收錄。

## 還原

以下指令用 bash 執行。

一包：以 DEF-place-0 為例，它在 part1～part6；其他包把 `N`、`A`、`B` 換成上表的編號和範圍。

```bash
N=0; A=1; B=6
D='CircuitNet-N28/raw_data/LEF&DEF/place-DEF'
for i in $(seq $A $B); do git clone --depth 1 https://github.com/chihyu-wang-tsmc/CircuitNet1_placeDEF-part$i.git; done
for i in $(seq $A $B); do cat CircuitNet1_placeDEF-part$i/"$D"/DEF-place-$N.tar.gz.part??; done > DEF-place-$N.tar.gz
grep "/DEF-place-$N.tar.gz\$" CircuitNet1_placeDEF-part$A/SHA256SUMS | sed "s#  $D/#  #" | sha256sum -c
tar -xzf DEF-place-$N.tar.gz    # 解出 DEF/*.def.gz
```

全部 21 包（合併後約 53 GB，解壓後更大，先確認空間）：

```bash
for i in $(seq 1 105); do git clone --depth 1 https://github.com/chihyu-wang-tsmc/CircuitNet1_placeDEF-part$i.git; done
D='CircuitNet-N28/raw_data/LEF&DEF/place-DEF'
for N in $(seq 0 20); do
  for i in $(seq 1 105); do cat CircuitNet1_placeDEF-part$i/"$D"/DEF-place-$N.tar.gz.part?? 2>/dev/null; done > DEF-place-$N.tar.gz
done
cat CircuitNet1_placeDEF-part*/SHA256SUMS | sort -u | sed "s#  $D/#  #" | sha256sum -c
```
