# Step 4 - Your first photo

*[3 WiFi](Step-3-Connect-to-WiFi) → **4 First photo** → [5 Calendar](Step-5-Show-Your-Calendar)*

This is the first win: a picture of your own on the frame.

## Open the web page

On a phone or computer in the same network, open **`http://photoframe.local`** (or the frame's IP address). Make sure the frame is awake ([why?](Start-Here#good-to-know-before-you-start)).

<img src="images/web-ui-upload.png" width="760" alt="The web page: Upload Image above, Settings below">

## Show a photo

1. In the **Gallery** choose **Upload Image** and pick a photo from your device. (Drag and drop works, too.)
2. The editor opens. Choose how the photo fits the frame:
   - **Cover** - fills the whole screen and crops the edges,
   - **Fit** - shows the whole photo with a border,
   - **Custom** - you move and zoom the photo yourself.
3. The preview shows **how the panel will draw it** - drag the slider between *Original* and *Processed*. The colours look different from your screen on purpose: the frame can only use a few inks, and the program mixes them with tiny dots. The *Processing* tab has presets (*Balanced*, *Dynamic*, *Vivid*, *Soft*, *Grayscale*) if you want a different look.
4. Choose an **album** and press:
   - **Display** to show it on the frame **right now**, or
   - **Upload** to **keep** it in the album (and show it later).
5. Wait a few seconds. The panel flashes while it redraws - that is normal for e-paper - and then keeps the picture without power.

> 🎉 That is a photo frame. Everything from here is optional.

## Let it change by itself (Auto Rotate)

1. Upload a few more photos (see **many at once** below).
2. **Settings → Auto Rotate**: switch it on and choose **when** the picture changes (for example every few hours, or at set times).
3. **Save Settings.**

The frame wakes at those times, shows the next picture and goes back to sleep.

<details>
<summary><b>Upload many photos at once</b></summary>

In the upload dialog, select **several files** (up to 200) or drop them on the upload area. A queue lists them; nothing is sent until you press **Upload N files**. Photos are converted in your browser with your current processing settings. Files that are already prepared for the screen (`.epdgz`, or a PNG of exactly the screen's size) are sent as they are. *More: [Build options](Build-Options-and-Editions) (`multi-upload`).*

</details>

<details>
<summary><b>The frame refuses a photo ("duplicate")</b></summary>

The extended edition can detect when you upload the **same image twice**. By default it refuses it and tells you which file it duplicates; the page offers **Upload anyway**. You can change this under *Settings → Maintenance → Duplicate Images* (refuse, store but warn, or do nothing; by file or by picture).

</details>

<details>
<summary><b>Put the weather, a caption or a battery warning on the photo</b></summary>

The frame can draw a **weather bar**, **headlines**, a **caption** (for example the capture date), a **low-battery badge** or the **room climate** on a photo - *Settings → Overlays*. See [Overlays on photos](Photo-Overlays).

</details>

<details>
<summary><b>No memory card? Where are my photos?</b></summary>

Boards with internal flash (the Seeed XIAO boards) keep photos in the frame itself. The reTerminal boards use a card when one is inserted and the internal flash otherwise. The Waveshare PhotoPainter and the M5Paper keep photos on the memory card (FAT32).

</details>

<details>
<summary><b>I do not like the colours</b></summary>

- Try another preset in the Processing tab.
- The **Palette** tab can **calibrate** the frame to your own panel - useful because every panel is a little different. The reason: the frame uses the *measured* colours of the panel ([why that matters](Image-Quality-and-Colours)).
- *Compress Dynamic Range* (Processing tab) maps the brightness of the photo to the panel's real white point; it is on in the default preset.

</details>

<details>
<summary><b>I would rather fetch pictures from the internet (URL mode) or a computer</b></summary>

Auto Rotate can also **fetch a picture from a web address** each time (for example from an image server). The frame keeps the current picture if a fetch fails and shows the reason in *Settings → Auto Rotate*. An offline command-line tool can also prepare photos on your computer and serve or upload them. See [The HTTP API at a glance](The-HTTP-API-at-a-Glance).

</details>

---

**Next → [Step 5: Show your calendar](Step-5-Show-Your-Calendar)** · [Back: WiFi](Step-3-Connect-to-WiFi) · [Problems?](Troubleshooting-and-FAQ)
