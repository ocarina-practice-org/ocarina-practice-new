# 課後樂譜練習（公開版 v1）

可直接部署到 GitHub Pages 的靜態網站：把本目錄全部檔案推到 repo，
在 GitHub repo Settings → Pages 選分支根目錄即可。無需 build。

## 檔案
- `index.html` — 全部程式（學生端、老師後台、練習畫面、伴奏、麥克風判定）
- `seed-song.musicxml` — 內建種子歌 Merry Go Round of Life（陶笛版），曲庫空時自動顯示
- `firestore-rules-addition.txt` — 需加進 sonora-class 現有 Firestore 規則的三段（發布前必做）

## 資料（Firebase 專案 sonora-class）
- `practiceSongs`：title, tempo, kind(xml/pdf), xmlText 或 pdfDataUrl（小檔）, createdAt
- `practiceTasks`：type(mission/homework), title, desc, branch（全部或分部）, deadline,
  items[{songId, songTitle, startMeasure, endMeasure, speedPct, note}], createdAt, active
- `practiceSessions`：branch, name, songTitle, taskTitle, attempted, total, pitchScore, rhythmScore, at

學生免登入讀曲庫/任務、寫自己的練習紀錄；老師用 Google 登入
（elfland95@gmail.com）後才能寫曲庫/任務、讀全部紀錄。
讀取失敗或曲庫空時自動用內建示範資料；寫入失敗先存手機 localStorage 佇列，連上後補傳。

## 部署前檢查
1. Firestore 規則已加入 `firestore-rules-addition.txt` 三段並發布。
2. Firebase Auth 已啟用 Google 登入，且授權網域包含 GitHub Pages 網域
   （Authentication → Settings → Authorized domains）。
3. 老師先登入後台上傳樂譜、發布任務，再把連結給學生（建議用手機預設瀏覽器開，麥克風才好授權）。

## 功能摘要
- 學生選分部（仙境/港和/里港/高雄常態班/屏東常態班）+ 名字登入（記住），
  看本週任務與功課（依分部過濾、多項目），或自由選曲；任務段落只顯示指定小節。
- SVG 整頁多行五線譜（每行 2 小節、自動捲動、藍色游標、點小節跳播、循環整段），
  簡譜固定調 C=1 高八度（C4=高音1），和弦標示在小節上方。
- 速度 100/85/70% + 自訂 40–150%（顯示換算 BPM）；聆聽/跟著吹；
  單獨吹奏/跟著伴奏吹；9 種伴奏風格、6 種樂器（WebAudio 合成）、
  前奏/尾奏各 2 小節、伴奏音量預設 60%、master limiter 防爆音、試聽伴奏。
- 麥克風 autocorrelation 音高判定（太低-準-太高、±50 音分算準）；
  跟吹結束給音準/節奏分數，至少吹到一半音才存紀錄，聆聽不計次。

## 已知限制
- 五線譜為基本繪製：連音線/延音線、裝飾音、多聲部、反覆記號跳轉未完整呈現；
  和弦以 MusicXML harmony 優先，否則依調號+旋律推測，可能需老師確認。
- PDF 曲目只顯示樂譜 + 節拍器，不做音高判定（需 MusicXML 才有完整判定）。
- 大型 MusicXML/PDF 受 Firestore 單文件大小限制（PDF 上限 700KB）。
- 麥克風判定準確度需以真實陶笛在手機上實測（伴奏聲可能被麥克風收到）。
