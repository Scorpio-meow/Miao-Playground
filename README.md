# 貓咪遊樂場 (Miao Playground)

歡迎來到貓咪遊樂場。本專案庫收錄了多個不同類型、使用不同技術開發的趣味小遊戲與互動小工具，旨在提供豐富的互動體驗與清晰的程式碼範例。

---

## 專案導覽

本遊樂場目前包含以下五個子專案，點最右欄的「檢視說明」可以看各款的詳細文件：

| 專案名稱 | 執行環境 | 主要技術 | 簡介 | 詳細文件 |
| :--- | :--- | :--- | :--- | :--- |
| **液體解鎖 (Liquid Cipher)** | 網頁瀏覽器 | HTML5 Canvas / Web Audio API / Web Worker / PWA | 無限關卡的試劑分離解謎遊戲，後期加入隱藏液層與鎖定試管，另有每日關卡。每關以 BFS 驗證可解並計算最少步數，支援 PWA 離線遊玩。 | [檢視說明](https://github.com/Scorpio-meow/Liquid-Cipher#readme) |
| **星塵迷宮 (Stardust Labyrinth)** | 網頁瀏覽器 / 終端機 | HTML5 Canvas / Web Audio API / Python 3 | 回合制迷宮冒險遊戲。網頁版有隨機迷宮、無限關卡、三種性格的幽靈與限時道具；終端機版是單一地圖的純文字原版。 | [檢視說明](https://github.com/Scorpio-meow/Stardust-Labyrinth#readme) |
| **量子猜拳 (Quantum Duel)** | 網頁瀏覽器 / 終端機 | HTML5 / Web Audio API / Python 3 | 結合斬擊、格擋與蓄能的回合制心理戰。網頁版有三種難度與三戰兩勝，困難 AI 會記住你的出招習慣；兩個版本規則相同。 | [檢視說明](https://github.com/Scorpio-meow/Quantum-Duel#readme) |
| **愛情進行時 (Love in Progress)** | 桌面視窗 | Python 3 / Tkinter | 以大量提示彈窗排出心形再鋪滿螢幕的趣味程式，文字、顏色與數量可用設定檔調整，點擊任一彈窗就能退出。 | [檢視說明](https://github.com/Scorpio-meow/Love-in-Progress#readme) |
| **猜數字遊戲 (Guess the Number)** | 網頁瀏覽器 | HTML5 / CSS3 / JavaScript | 在次數用完前猜出數字，有三種難度，以數線呈現還有可能的範圍，並記錄最佳成績與連勝。 | [檢視說明](https://github.com/Scorpio-meow/Guess-the-number#readme) |

---

## 線上遊玩

不需要安裝，點連結就能玩：

- [液體解鎖 (Liquid Cipher)](https://scorpio-meow.github.io/Liquid-Cipher/)
- [星塵迷宮 (Stardust Labyrinth)](https://scorpio-meow.github.io/Stardust-Labyrinth/)
- [量子猜拳 (Quantum Duel)](https://scorpio-meow.github.io/Quantum-Duel/)
- [猜數字遊戲 (Guess the Number)](https://scorpio-meow.github.io/Guess-the-number/)

---

## 快速開始

### 複製專案庫

各遊戲以 Git 子模組（submodule）的形式收錄，複製時請加上 `--recurse-submodules`，才會一併下載所有遊戲：

```bash
git clone --recurse-submodules https://github.com/Scorpio-meow/Miao-Playground.git
cd Miao-Playground
```

> [!TIP]
> 如果已經複製過但遊戲資料夾是空的，請在專案根目錄執行 `git submodule update --init --recursive`。

### 執行網頁版遊戲 (Liquid Cipher / Stardust Labyrinth / Quantum Duel / Guess the Number)

網頁版遊戲無須進行任何編譯，但除了猜數字遊戲可以直接開啟 `index.html`，其他三款使用 ES Modules，必須透過靜態伺服器開啟。使用 Bun 在遊戲目錄下啟動：

```bash
# 進入遊戲目錄
cd Liquid-Cipher

# 啟動靜態伺服器
bunx serve .
```

啟動後，請在瀏覽器中造訪終端機所顯示的位址（預設為 `http://localhost:3000`）。

### 執行 Python 遊戲與工具 (Stardust Labyrinth / Quantum Duel / Love in Progress)

這三款不需要安裝任何套件。星塵迷宮與量子猜拳的終端機版需要 Python 3.7 以上，愛情進行時需要 Python 3.8 以上。

```bash
# 進入專案目錄
cd Quantum-Duel

# 執行程式
python "Quantum Duel.py"
```

> [!NOTE]
> 「愛情進行時 (Love in Progress)」需要 Tkinter 繪圖庫支援。若在 Linux 系統下執行遇到缺乏 Tkinter 的錯誤，請使用系統套件管理工具安裝，例如：`sudo apt-get install python3-tk`。這個程式會產生數百個置頂彈窗，執行前請先閱讀它的說明；要中途結束時，點擊任一彈窗即可。

---

## 參與貢獻

每款遊戲都是獨立的 GitHub 專案，遊戲本身的錯誤回報、功能建議與 Pull Request 請到對應的子專案提交；總覽文件與子模組設定的修改則在本專案庫進行。開始之前請先閱讀：

- [貢獻指南](./CONTRIBUTING.md)：開發環境、Commit 規範與 Pull Request 流程
- [行為準則](./CODE_OF_CONDUCT.md)：參與社群的互動規範
- [安全性政策](./SECURITY.md)：如何私下回報安全性漏洞
- [無障礙聲明](./ACCESSIBILITY.md)：支援環境、已知限制與回報管道

---

## 授權條款

本專案庫採用 [MIT License](./LICENSE) 授權釋出，各子專案的授權條款請見其各自的 LICENSE 檔案。
