# problem-reframe（問題重新定義診斷）

`problem-reframe` 是一個遵循開放 Agent Skills 標準（適用於 Antigravity、Claude Code、Codex 等）的診斷型 Skill，用來**判斷「這次該不該重新定義問題」**，而不是逢題必拆、每次都強行重新定義問題。

> 核心理念：創意是把一件事拆開（包含背後的目標與前提），改變其中一個環節，讓最後得到的價值比原本更好或更出人意料。最高層的創意是「發現原本的問題問錯了」，但這也最容易淪為迴避問題。

## 這個 Skill 解決什麼問題

多數「第一性原理」或「問題重構」Prompt 有四個常見通病：逢題必拆、AI 自己代答五個為什麼、一次亂改多個變因、以及把「做不到」包裝成「這個問題不重要」。

`problem-reframe` 加上四道強制護欄，把診斷收斂成可驗證的短卡：

```text
1. 原樣記錄需求（不改寫）
-> 2. 煞車閘門（問題清楚＋硬限制為真 -> 直接建議不重新定義並結束）
-> 3. 問三次「為什麼要這個？」（每層停等使用者回答，嚴禁 AI 代答）
-> 4. 五面向拆解（目標／前提／限制／對象／評價標準，標註 [事實] 或 [假設]）
-> 5. 一次只改一項（產出 2–3 個候選新問題）
-> 6. 迴避檢查（更貼近需求者真正在意的事，還是只是對實作者方便？）
-> 7. 最小驗證動作（問誰、看什麼具體行為資料或紀錄）
-> 固定短卡輸出
```

## 觸發邊界

**應該觸發：**
- 使用者明確指定：「幫我重新定義問題」「這個問題是不是問錯了」「用 reframe 看看」
- 使用者表示卡關、需求模糊、或已經有最佳解但仍不滿意

**不要觸發：**
- 一般的開發實作、除錯、查資料、寫程式、翻譯、摘要
- 目標與硬限制皆已明確的執行任務

## 安裝方式

### Antigravity（全域安裝）

```bash
git clone https://github.com/NicheSam/problem-reframe.git ~/.gemini/config/skills/problem-reframe
```

Windows PowerShell：

```powershell
git clone https://github.com/NicheSam/problem-reframe.git "$env:USERPROFILE\.gemini\config\skills\problem-reframe"
```

### 專案工作區或其他支援 Agent Skills 的工具

將本倉庫放進專案的 `.agents/skills/problem-reframe/`（或 `.claude/skills/problem-reframe/`）即可自動載入。

## 觸發驗收測試句

**應該觸發：**
1. 「我一直卡在不知道部落格要不要加會員登入，用 reframe 看看這個問題是不是問錯了。」
2. 「我們已經把搜尋速度優化到 100 毫秒內了，算是目前最佳解，但使用者還是覺得不好用，幫我重新定義問題。」
3. 「老闆要我做一個內部知識庫聊天機器人，但我總覺得需求很模糊、不知道做完誰會用，這題該怎麼拆？」

**不該觸發：**
1. 「幫我寫一個 Python 腳本，把資料夾裡所有 CSV 檔合併成一個 Excel。」
2. 「這段 React `useEffect` 會無限重渲染，幫我找出 bug 並修好。」
3. 「幫我查一下 LINE Messaging API 的 Webhook 簽章驗證怎麼寫。」

## 檔案結構

```text
problem-reframe/
├── SKILL.md      # 主指令檔（含 frontmatter、7 步驟流程、固定短卡與完整範例）
├── README.md     # 說明與安裝指南
└── .gitignore
```
