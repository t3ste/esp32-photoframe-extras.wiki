# Step 3 - Connect to WiFi

*[2 Install](Step-2-Install-the-Firmware) → **3 WiFi** → [4 First photo](Step-4-Your-First-Photo)*

The frame needs to know your WiFi name and password once. After that it remembers them. Pick **one** of the three ways.

> **2.4 GHz only.** If your router has one name for both bands and the frame does not connect, give the 2.4 GHz band its own name or switch the router's "5 GHz only" off.

## Way 1: The frame's own WiFi (works on every board)

1. After the flash, the frame starts a WiFi network called **`PhotoFrame - A1B2C3`** (the last six characters are different on every frame).
2. On your phone or computer, **connect to that network**. A page may open by itself ("captive portal").
3. If nothing opens, go to **`http://192.168.4.1`** in a browser.
4. **Choose your home WiFi**, type its password and confirm.
5. The frame tests the connection. If it works, it **saves** the data and joins your network; the setup network disappears.

## Way 2: A text file on the memory card (boards with a card)

1. On the card, create a plain-text file called **`wifi.txt`** with three lines:

   ```
   YourWiFiName
   YourWiFiPassword
   KitchenFrame
   ```

   Line 1 is the WiFi name, line 2 the password, line 3 the frame's name (optional; the default is `PhotoFrame`). No quotes, no extra characters. The file may be on the top level of the card or in a `config` folder.
2. Put the card in the frame and switch it on.
3. The frame reads the file, saves the data and connects. The file is **deleted** afterwards, so your password does not stay on the card.

If the password was wrong, the frame forgets it and falls back to Way 1.

## Way 3: The companion app

Install the **ESP Frame** app (iOS: App Store, Android: Google Play). Tap **+**; the app finds the frame's setup network, connects and guides you through the WiFi settings.

## Find the frame afterwards

- Try **`http://photoframe.local`** (or the name you gave it) in a browser on the same network.
- If that does not work, look for the frame in your router's list of devices and use its **IP address**: `http://<that address>`.

> 💡 Give the frame a **fixed address** in your router (a "DHCP reservation"). Then the address in your bookmarks and in Home Assistant never changes.

<details>
<summary><b>The page does not open</b></summary>

- Is the frame **awake**? A frame on battery sleeps and its page is off. Press the wake button ([Everyday use](Everyday-Use#the-buttons)), wait a few seconds, try again.
- Are phone and frame on the **same network**? A guest network usually cannot see other devices.
- Try the IP address instead of `photoframe.local` - some networks do not resolve that name.
- Still stuck: [Troubleshooting and FAQ](Troubleshooting-and-FAQ).

</details>

<details>
<summary><b>I want to change the WiFi later</b></summary>

Put a new `wifi.txt` on the card after clearing the stored credentials, or erase the settings over USB and start again with Way 1. A frame whose password is *rejected* goes back to setup by itself; a frame that merely cannot see the router keeps your data and keeps trying.

</details>

---

**Next → [Step 4: Your first photo](Step-4-Your-First-Photo)** · [Back: Install](Step-2-Install-the-Firmware) · [Problems?](Troubleshooting-and-FAQ)
