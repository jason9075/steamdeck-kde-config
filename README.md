# KDE Plasma 6 快捷鍵

## 關閉單按 Super 開啟應用程式選單

Steam Deck 重灌後，進入 SteamOS 桌面模式，在終端機以目前登入的使用者執行以下指令。KDE 稱 Super 鍵為 Meta。

```sh
busctl --user call org.kde.kglobalaccel /kglobalaccel org.kde.KGlobalAccel \
  setForeignShortcutKeys 'asa(ai)' 4 plasmashell \
  'activate application launcher' Plasma 'Activate Application Launcher' 0
```

這會立即清除 Plasma 的單鍵選單綁定，並將設定寫入 `~/.config/kglobalshortcutsrc`。這台 Steam Deck 的 `Alt+F1` 由選單小工具單獨綁定，所以仍可用它開選單。`Super+數字` 和平鋪快捷鍵也可繼續使用。

執行後按一下 `Super`，確認選單沒有跳出，再按 `Alt+F1` 確認選單可以開啟。也可以查看儲存的設定。

```sh
rg '^activate application launcher=' ~/.config/kglobalshortcutsrc
```

該行應以 `activate application launcher=none,` 開頭。後面列出的 `Meta` 和 `Alt+F1` 是預設值欄位。
