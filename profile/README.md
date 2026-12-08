# drwustudio

好奇，也懶。做小工具讓方便的事更方便、實用的東西更實用。

## 作品

### [skill-hub](https://github.com/drwustudio/skill-hub)
看得到自己手上有哪些 Agent Skills 的本機儀表板。

**起點**

技能放在 GitHub 給各 AI 平台共用，用久了就忘記：手上有哪些、哪個是最新版、哪個早就沒在用。

**想法**

不另外維護清單。需要的資料電腦裡本來就有：

| 想知道的事 | 從哪裡讀 |
|---|---|
| 這個技能做什麼、怎麼觸發 | `SKILL.md` |
| 改過哪些版本 | git 歷史 |
| 最近有沒有在用、用在哪個專案 | 各平台的本機紀錄 |

讀進來、整理好，產生一頁 HTML。

**開發歷程**

1. **先看得見**：列出技能、版本與用途。
2. **再找得到**：加上分類、依專案檢視、資安審查狀態，以及首次設定精靈。
3. **公開之前**：寫發布規範與推送前檢查，確保 repo 裡只有程式，沒有個人資料。
4. **要夠快**：產生時間從約 20 秒降到 2 秒。慢的工具，懶人不會想開。
5. **要夠懶**：儀表板上直接按「更新資料」（Windows）。

**幾個取捨**

- 零相依，只用 Node.js 內建模組，不用 `npm install`。
- 資料只留在本機；只有加上 `--remote` 才會連網查第三方技能的上游版本。
- 只讀不改你的技能資料夾。

**試試看**（需要 Node.js 20 以上與 git）

```bash
git clone https://github.com/drwustudio/skill-hub.git
cd skill-hub
npm run demo
```

示範會用假資料產生 `out/demo/index.html`，用瀏覽器打開就能看。

## 回饋

覺得有用請按 Star；遇到問題或有想法，歡迎開 [Issue](https://github.com/drwustudio/skill-hub/issues)。

---

*Small local tools that make convenient things more convenient. [skill-hub](https://github.com/drwustudio/skill-hub) is a zero-dependency local dashboard for your Agent Skills.*
