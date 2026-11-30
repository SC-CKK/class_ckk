# 個人作業 2：專案時程規劃（圖 3-27）

## 1. 任務清單與開始／結束時間表

| 任務 | 說明 | 需時(天) | 前置任務 | 最早開始(ES) | 最早結束(EF) |
| :-: | :-- | :-: | :-: | :-: | :-: |
| 1 | 研擬計畫 | 1 | - | 0 | 1 |
| 2 | 任務分配 | 4 | 1 | 1 | 5 |
| 3 | 取得硬體 | 17 | 1 | 1 | 18 |
| 4 | 程式開發 | 70 | 2 | 5 | 75 |
| 5 | 安裝硬體 | 10 | 3 | 18 | 28 |
| 6 | 程式測試 | 30 | 4 | 75 | 105 |
| 7 | 撰寫使用手冊 | 25 | 5 | 28 | 53 |
| 8 | 轉換檔案 | 20 | 5 | 28 | 48 |

---

## 2. PERT/CPM 圖

```mermaid
flowchart LR
    T1["1. 研擬計畫 (1天)"] --> T2["2. 任務分配 (4天)"]
    T1 --> T3["3. 取得硬體 (17天)"]
    T2 --> T4["4. 程式開發 (70天)"]
    T3 --> T5["5. 安裝硬體 (10天)"]
    T4 --> T6["6. 程式測試 (30天)"]
    T5 --> T7["7. 撰寫使用手冊 (25天)"]
    T5 --> T8["8. 轉換檔案 (20天)"]


    %% 標記關鍵路徑樣式（紅色粗框）
    style T1 stroke:#ff0000,stroke-width:3px
    style T2 stroke:#ff0000,stroke-width:3px
    style T4 stroke:#ff0000,stroke-width:3px
    style T6 stroke:#ff0000,stroke-width:3px
```
## 3. 甘特圖 (Gantt Chart)

```mermaid
gantt
    title 圖 3-27 專案甘特圖
    dateFormat  YYYY-MM-DD
    axisFormat  %m/%d

    section 專案任務
    1. 研擬計畫       :crit, t1, 2026-10-01, 1d
    2. 任務分配       :crit, t2, after t1, 4d
    3. 取得硬體       :t3, after t1, 17d
    4. 程式開發       :crit, t4, after t2, 70d
    5. 安裝硬體       :t5, after t3, 10d
    6. 程式測試       :crit, t6, after t4, 30d
    7. 撰寫使用手冊   :t7, after t5, 25d
    8. 轉換檔案       :t8, after t5, 20d
```

## 4. 關鍵路徑 (Critical Path)
* **目前路徑（任務 1～8）**：`1 → 2 → 4 → 6`（累計 105 天）
