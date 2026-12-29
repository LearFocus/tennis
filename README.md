# 怦怦網球

可愛的情侶網球網頁遊戲，單打、雙打都能玩。

直接玩：https://learfocus.github.io/tennis/

- 對手：賴床熊、已讀不回貓、吃醋兔、夜鷹
- 賽制：一局決勝負、三戰兩勝、達陣模式（先達 6 到 11 分）
- 電腦用 W A S D 移動、方向鍵擊球；手機用搖桿和四顆擊球鍵
- 好友連線：建立房間後把邀請碼傳給好友，一對一單打，最多同時 30 場

遊戲都在 `index.html`。好友連線使用 Firebase Realtime Database，規則在 `database.rules.json`；單機模式不需要連線。
