---
name: skill-repo-push
description: 把技能 push 到公開 GitHub repo msehubs/skill-library 的固定流程。Lu 說「照清單 push」「push 到公開 repo」「不上傳 LOCAL-CONFIG.md」，或要求把新學／新裝的技能上傳到公開 repo 時使用。
---


# 技能 Push 到公開 Repo

把 Lu 核准清單內的技能檔案上傳到公開 repo `msehubs/skill-library`，不多不少，並驗證到 Lu 看得到的狀態為止。本手冊由 Lu 與史馬特於 2026-12-29 真做一遍（skill-forge 的 push）後鍛打而成。

## 需要的材料

- 要 push 的技能本機資料夾（`~/workspace/custom-skills/<slug>/`）
- 每個技能的來源與授權（公開來源網址，或註明無公開來源）
- 上一次 push 的暫存 ATTRIBUTION.md（在 `~/workspace/goals/goal-3/hidden_files/repo-upload-*/`，取最新一份當底稿）

## 順序

1. **先列清單，等 Lu 核准。** 清單寫明每個檔案的 repo 路徑；Lu 核准前不開始上傳。清單外的檔案一律不上傳，README 和既有技能不動。
2. **備暫存檔。** 在 `hidden_files/repo-upload-<日期>/` 建 `skills/<slug>/SKILL.md` 與更新後的 `ATTRIBUTION.md`。上傳版只留上游原文：移除本機 SKILL.md 的 LOCAL-CONFIG 指向行，其餘不改。
3. **掃描暫存檔。** 確認無 `LOCAL-CONFIG` 引用、無本機路徑、無個資、無密鑰字樣；掃描結果寫進給 Lu 的回報。
4. **上傳。** 需要 GitHub 已保存登入，改用內建瀏覽器並向 Lu 說明原因（Lightpanda 為 default 的例外）。GitHub 網頁上傳一次只能上傳到同一目錄，不同路徑分開 commit，每個 commit 只含清單內的檔案。
5. **驗證。** 開啟新檔案的 GitHub 頁面確認存在且內容正確；跑技能庫連結檢查（checklinks）；回報 repo 現含幾份 SKILL.md。
6. **回報。** 結論先行：push 完成與 repo 總數；只上傳了什麼、沒上傳什麼；commit 連結；驗證結果；存取了哪些來源、執行了哪些動作。

## 規矩

- `LOCAL-CONFIG.md` 永不上傳。這是 Lu 每次核准時的原話，沒有例外。
- ATTRIBUTION.md 與技能同步更新：每個技能一行，註明來源與授權；沒有公開來源網址就不填假連結，改註明作者與授權；references 沒跟上就註明「references not included」。
- references、LICENSE 等附加檔案是否跟上，先問 Lu，不自行決定。預設照舊格式：只上傳 SKILL.md＋ATTRIBUTION.md。
- 授權無法確認的技能不 push、不對外散布（例如 Lu 上傳、未附授權的技能包）。
- 上傳頁面若顯示清單以外的變更，停下來回報 Lu，不要提交。
- push、加入技能庫、修改常設檔案各自需要 Lu 核准，互不代替；核准 push 不等於核准入庫，反之亦然。
- 驗證以 Lu 看得到的狀態為準：檔案頁面開得起來、連結檢查失效 0 條，才說完成；驗不到的明說未驗證，不猜。

## 例子

Lu：「好，照清單 push 這 2 個新技能到公開 repo msehubs/skill-library，不上傳 LOCAL-CONFIG.md」

做法：暫存 `skills/<slug-a>/SKILL.md`、`skills/<slug-b>/SKILL.md`（皆移除本地指向行）與更新的 `ATTRIBUTION.md`，掃描通過後用內建瀏覽器上傳（說明已保存登入的原因），驗證兩個檔案頁面與連結檢查，回報「push 完成，公開 repo 現含 N 份技能 SKILL.md」，附 commit 連結與存取／動作核對。
