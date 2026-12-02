# Installation

The project has two script files:

- `Add Border.jsx` adds the border.
- `Remove Border.jsx` (optional companion) restores the original crop and can delete the border layer.
- `Edit Border Presets.jsx` (optional companion) adds, edits and deletes the border width presets.

There's also a settings file, `Add Border Presets.txt`, which holds the border width presets. It isn't a script: it just has to sit in the same folder as `Add Border.jsx`. Without it, Add Border still works, but the **Preset** option is disabled.

Photoshop scripts aren't imported; Photoshop either finds them in its **Scripts** folder or runs them from a file you pick. Each script is installed the same way.

## 1. Download the scripts

Download these from the repository (use the **Download raw file** button on each page):

- [`src/Add Border.jsx`](https://github.com/lendres/Photoshop-Add-Solid-Color-Border/blob/main/src/Add%20Border.jsx)
- [`src/Remove Border.jsx`](https://github.com/lendres/Photoshop-Add-Solid-Color-Border/blob/main/src/Remove%20Border.jsx) (optional)
- [`src/Edit Border Presets.jsx`](https://github.com/lendres/Photoshop-Add-Solid-Color-Border/blob/main/src/Edit%20Border%20Presets.jsx) (optional)
- [`src/Add Border Presets.txt`](https://github.com/lendres/Photoshop-Add-Solid-Color-Border/blob/main/src/Add%20Border%20Presets.txt) (border width presets)

Make sure each file name still ends in `.jsx`. Some browsers or editors add `.txt`, which stops Photoshop from recognizing it.

## 2. Copy it to Photoshop's Scripts folder (recommended)

Installing the scripts this way adds **Add Border** (and **Remove Border** and **Edit Border Presets**) to the **File › Scripts** menu permanently.

1. Close Photoshop.
2. Copy `Add Border.jsx`, `Remove Border.jsx`, `Edit Border Presets.jsx` and `Add Border Presets.txt` into the `Presets\Scripts` folder inside your Photoshop installation:
   - **Windows:** `C:\Program Files\Adobe\Adobe Photoshop <version>\Presets\Scripts`
   - **macOS:** `/Applications/Adobe Photoshop <version>/Presets/Scripts`

   Replace `<version>` with your version, for example `2026`. Windows may ask for administrator permission; click **Continue**.
3. Start Photoshop.

### Running it

Open a photo and choose **File › Scripts › Add Border**. To restore the original crop later, open the bordered file and choose **File › Scripts › Remove Border**.

You only need to do this installation once. Photoshop finds the script every time it starts, and it rereads the file each time it runs, so replacing the file with a newer version takes effect on the next run. A restart is only needed when a script is added, renamed or removed.

### Optional: run it from an action or a shortcut

- **Action:** in the **Actions** panel, click **Create new action**, name it "Add Border" (assign a function key if you like) and click **Record**. From the Actions panel menu choose **Insert Menu Item…**, then choose **File › Scripts › Add Border** and click **OK**. Click **Stop**. Playing the action now opens the Add Border dialog.
- **Keyboard shortcut:** choose **Edit › Keyboard Shortcuts**, select **Application Menus**, expand **File › Scripts**, and assign a key to **Add Border**.

## 3. Fallback: run it from any folder with File › Scripts › Browse

Use this if you can't copy the file into the Photoshop folder (for example, no administrator rights), or if the script doesn't appear in the menu.

1. Save `Add Border.jsx` anywhere, for example a folder in your Documents. Put `Add Border Presets.txt` (and `Edit Border Presets.jsx`, if you use it) in the same folder. Edit Border Presets edits the presets file in its own folder, so keep the two together.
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

Delete `Add Border.jsx`, `Remove Border.jsx`, `Edit Border Presets.jsx` and `Add Border Presets.txt` from the `Presets\Scripts` folder and restart Photoshop.
