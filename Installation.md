# Installation

Add Border is a single script file, `Add Border.jsx`. Photoshop scripts aren't imported; Photoshop either finds them in its **Scripts** folder or runs them from a file you pick.

## 1. Download the script

Download [`src/Add Border.jsx`](https://github.com/lendres/Photoshop-Add-Solid-Color-Border/blob/main/src/Add%20Border.jsx) from the repository (use the **Download raw file** button on that page).

Make sure the file name still ends in `.jsx`. Some browsers or editors add `.txt`, which stops Photoshop from recognizing it.

## 2. Copy it to Photoshop's Scripts folder (recommended)

Installing the script this way adds **Add Border** to the **File › Scripts** menu permanently.

1. Close Photoshop.
2. Copy `Add Border.jsx` into the `Presets\Scripts` folder inside your Photoshop installation:
   - **Windows:** `C:\Program Files\Adobe\Adobe Photoshop <version>\Presets\Scripts`
   - **macOS:** `/Applications/Adobe Photoshop <version>/Presets/Scripts`

   Replace `<version>` with your version, for example `2026`. Windows may ask for administrator permission; click **Continue**.
3. Start Photoshop.

### Running it

Open a photo and choose **File › Scripts › Add Border**.

You only need to do this installation once. Photoshop finds the script every time it starts, and it rereads the file each time it runs, so replacing the file with a newer version takes effect on the next run. A restart is only needed when a script is added, renamed or removed.

### Optional: run it from an action or a shortcut

- **Action:** in the **Actions** panel, click **Create new action**, name it "Add Border" (assign a function key if you like) and click **Record**. From the Actions panel menu choose **Insert Menu Item…**, then choose **File › Scripts › Add Border** and click **OK**. Click **Stop**. Playing the action now opens the Add Border dialog.
- **Keyboard shortcut:** choose **Edit › Keyboard Shortcuts**, select **Application Menus**, expand **File › Scripts**, and assign a key to **Add Border**.

## 3. Fallback: run it from any folder with File › Scripts › Browse

Use this if you can't copy the file into the Photoshop folder (for example, no administrator rights), or if the script doesn't appear in the menu.

1. Save `Add Border.jsx` anywhere, for example a folder in your Documents.
2. Open a photo in Photoshop.
3. Choose **File › Scripts › Browse…** and select `Add Border.jsx`.

Photoshop runs the script but doesn't remember it, so you'll browse to it each time. To avoid that, record an action while you run it:

1. In the **Actions** panel, click **Create new action**, name it and click **Record**.
2. Choose **File › Scripts › Browse…**, select `Add Border.jsx`, and complete the script's dialogs on an open photo.
3. Click **Stop**, then undo the border on that photo if you don't want it.

The action stores the script's full path, so it stops working if the file is moved, renamed, or kept on a drive that isn't connected.

## Sharing an action with others

An action only contains a reference to the script, not the script itself. Anyone you share an `.atn` file with must install `Add Border.jsx` first, ideally with the Scripts-folder method, which doesn't depend on folder paths.

## Troubleshooting

| Problem | Fix |
|---|---|
| **Add Border** isn't in **File › Scripts** | Restart Photoshop. Check the file is in the `Presets\Scripts` folder of the version you're running and that its name ends in `.jsx`. |
| Message that the document mode isn't supported | Convert the image with **Image › Mode › RGB Color** (or CMYK/Grayscale/Lab) and run it again. |
| The action reports it can't find the script | The action was recorded with **Browse…** and the file has moved. Re-record the action, or install the script in the Scripts folder. |

## Uninstalling

Delete `Add Border.jsx` from the `Presets\Scripts` folder and restart Photoshop.
