# Codewars Swift Practice

這個專案包含了多個 Codewars 程式挑戰的 Swift 語言實作。

## 檔案說明

- **[disemvowel.swift](disemvowel.swift)**：將字串中的所有母音（a, e, i, o, u）移除。
- **[good_vs_evil.swift](good_vs_evil.swift)**：善惡大戰力量計算，根據不同種族的權重判斷哪一方獲勝。
- **[thirt.swift](thirt.swift)**：實作數字被 13 整除的特殊規則，並找出其最終的穩定狀態值。

## 如何執行

確保您的系統已安裝 Swift 工具鏈，然後在終端機中使用以下指令執行檔案：

```bash
# 執行特定檔案
swift <filename>.swift

# 例如：
swift disemvowel.swift
```

## 優化與改進

此專案已進行重構與優化，改進點包括：
- 使用更現代的 Swift 語句（如 `filter`, `zip`, `reduce`）。
- 增強輸入安全性檢查。
- 修正邏輯錯誤（特別是 `thirt.swift` 的終止條件）。
