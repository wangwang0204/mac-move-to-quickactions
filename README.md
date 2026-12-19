# 移動到 ⋯ / Move To…

[繁體中文](#繁體中文) · [English](#english)

## 繁體中文

在 macOS Finder 選取一個或多個檔案或資料夾，執行「移動到 ..」，選一次目的地，Finder 就會逐項移動。需要 macOS 與內建的 Automator。

**語言支援**　v0.0.0 的工作流程只有繁體中文。Finder 選單名稱、對話框和提示文字目前都以繁體中文顯示。

### 用 AI agent 安裝

把下方整段貼給能在你這台 Mac 使用終端機的 agent。

```text
請在我目前使用的 Mac 帳號安裝「移動到 ..」Finder 快速動作。

ZIP 下載網址：
https://github.com/wangwang0204/mac-move-to-quickactions/releases/download/v0.0.0/move-to.workflow.zip

預期 SHA-256：
9deda27ba1e4060fb63068182b8fb1ed14e3b168cc3ea93b37d041d4700edc78

1. 確認終端機是在我這台 Mac 上執行。用 mktemp -d 建立暫存資料夾，以 curl -fL 下載 ZIP 到該處。用 shasum -a 256 核對雜湊。下載或比對失敗時，停止並回報。
2. 用 ditto -x -k 解壓 ZIP，確認含有完整的「移動到 .. .workflow」套件，再用 plutil -lint 檢查其中的 Contents/Info.plist 和 Contents/document.wflow。
3. 把整個套件複製到 ~/Library/Services/，必要時建立資料夾。使用目前帳號，無須 sudo。若同名套件內容相同，回報已安裝。若內容不同，請先詢問我是否要更新。若沙箱限制寫入，請申請這個資料夾的寫入權限。
4. 比對來源與已安裝的套件，回報安裝路徑，並說明如何在 Finder 右鍵選單找到「移動到 ..」。安裝後由我親自執行移動。
```

### 手動安裝與使用

1. 下載並解壓縮 ZIP，將整個 `移動到 .. .workflow` 套件放入 `~/Library/Services/`。 [下載 v0.0.0 ZIP](https://github.com/wangwang0204/mac-move-to-quickactions/releases/download/v0.0.0/move-to.workflow.zip)
2. 在 Finder 選取要移動的項目，按右鍵，從「快速動作」或「服務」子選單選「移動到 ..」。若選單沒有顯示，可在「快速動作」的「自訂」檢查 Finder 延伸功能是否啟用。
3. 在對話框選擇目的地資料夾。若 macOS 提示需要控制 Finder 的權限，請依提示選擇是否授權。

每個項目獨立處理。遇到錯誤時，已完成的項目會留在目的地，工作流程會繼續處理其餘項目。移到另一個磁碟時，Finder 可能會複製並保留原件。

### 本機實測

在 macOS 26.6.2 安裝發布 ZIP 後，已確認 Finder 右鍵選單會顯示快速動作。在同一磁碟上手動選取兩個測試檔並確認一次目的地，兩檔都成功抵達指定資料夾，來源已無這兩檔，移動前後的 SHA-256 均相符。

## English

Select one or more files or folders in macOS Finder, run the **「移動到 ..」** Quick Action, and choose a destination once. Finder processes the selected items one at a time. Requires macOS and its built-in Automator app.

**Language support** — The workflow in v0.0.0 is Traditional Chinese only. Its Finder menu label, dialogs, and messages appear in Traditional Chinese.

### Install with an AI agent

Copy the prompt below into an agent that can run terminal commands on your Mac.

```text
Install the “移動到 ..” Finder Quick Action for my current macOS account.

ZIP download URL:
https://github.com/wangwang0204/mac-move-to-quickactions/releases/download/v0.0.0/move-to.workflow.zip

Expected SHA-256:
9deda27ba1e4060fb63068182b8fb1ed14e3b168cc3ea93b37d041d4700edc78

1. Confirm that the terminal is running on my Mac. Create a temporary directory with mktemp -d and download the ZIP there with curl -fL. Verify its SHA-256 with shasum -a 256. Stop and report any download failure or checksum mismatch.
2. Extract the ZIP with ditto -x -k. Check for the complete “移動到 .. .workflow” bundle and run plutil -lint on its Contents/Info.plist and Contents/document.wflow.
3. Copy the entire bundle to ~/Library/Services/, creating the directory if needed. Use my current account without sudo. If an identical bundle is present, report that it is already installed. Ask before replacing a different bundle with the same name. If sandboxing blocks the write, request access to this directory.
4. Compare the installed and extracted bundles, report the installation path, and explain where to find “移動到 ..” in Finder’s context menu. Leave the first file move for me to run.
```

### Install and use manually

1. Download and extract the ZIP. Put the entire `移動到 .. .workflow` bundle in `~/Library/Services/`. [Download the v0.0.0 ZIP](https://github.com/wangwang0204/mac-move-to-quickactions/releases/download/v0.0.0/move-to.workflow.zip)
2. Select the items to move in Finder. Open the context menu and choose **「移動到 ..」** under **Quick Actions** or **Services**. If the action is missing, check whether the Finder extension is enabled under **Customize**.
3. Choose a destination folder. If macOS prompts for permission to control Finder, review the prompt and choose whether to grant it.

Each item is processed independently. If an item fails, completed moves remain in the destination and the workflow continues with the remaining items. When the destination is on another volume, Finder may copy the items and keep the originals.

### Local validation

On macOS 26.6.2, the Quick Action appeared in Finder’s context menu after installation from the release ZIP. A manual test moved two selected files on the same volume after one destination confirmation. Both files reached the destination, were absent from the source, and retained their SHA-256 checksums.
