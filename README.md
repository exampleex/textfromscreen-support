# Text from Screen — Support

**Text from Screen** is a lightweight macOS menu-bar app that turns anything on your screen—PDFs, photos, videos, scanned pages, or unselectable text—into copyable text instantly using Apple's built-in Vision engine[cite: 10].

- **Version:** 1.0[cite: 10]
- **Requirements:** macOS 14.0 or later[cite: 10]
- **Privacy:** 100% offline. No accounts, no analytics, no data collection[cite: 10].

---

## Need Help or Found a Bug?

- **Email:** [chatchai.hx9@gmail.com](mailto:chatchai.hx9@gmail.com)[cite: 7, 10]
- **GitHub Issues:** Open an issue in the **Issues** tab above with your macOS version and a brief description of what happened.

---

## Quick Start & Default Shortcuts

Text from Screen lives quietly in your menu bar with no Dock icon[cite: 8, 10]. Look for the `text.viewfinder` icon near the top-right of your screen[cite: 10].

| Action | Default Shortcut | Description |
| :--- | :---: | :--- |
| **Capture Text** | `⇧⌘2` | Drag over any text on screen to copy it to your clipboard[cite: 7, 10]. |
| **Read QR / Bar Code** | `⇧⌘1` | Drag over a QR code or barcode to decode and copy its payload[cite: 7, 10]. |
| **Clipboard History** | `⌥S` | Open the floating History panel (holds up to 10,000 entries)[cite: 7, 10]. |
| **Clipboard Log** | `⌥1` | Toggle saving text you copy in any app into History[cite: 7, 10]. |
| **Recognition Log in History** | `⌥2` | Toggle saving OCR and barcode captures into History[cite: 7, 10]. |

*All five shortcuts can be rebound or cleared in **Menu Bar Icon → Settings…***[cite: 7, 10]. Press `Esc` or right-click during a capture to cancel[cite: 10].

---

## Troubleshooting & FAQ

### Capture does nothing when I drag over text
macOS requires **Screen Recording** permission so the app can read pixels from your display[cite: 10].
1. Open **System Settings → Privacy & Security → Screen Recording**[cite: 10].
2. Enable **Text from Screen**[cite: 10].
3. Quit and relaunch **Text from Screen** from the menu bar[cite: 10].

### Which languages are supported?
Auto Detect is enabled by default and supports **15 languages**: English, French, Italian, German, Spanish, Portuguese, Chinese (Simplified and Traditional), Korean, Thai, Japanese, Russian, Vietnamese, Arabic, and Arabic (Najdi)[cite: 5, 10]. You can pin a specific language from the menu bar under **Recognition Language**[cite: 5, 10].

### Which QR and barcode formats are supported?
QR, Aztec, Data Matrix, PDF417, EAN-13, EAN-8, UPC, Code 128, Code 39, Code 93, ITF, and GS1[cite: 10].

### How do I export or clear my history?
Open **History** (`⌥S`)[cite: 10]:
- **Double-click** any row to copy it again[cite: 6, 10].
- Click **Export CSV…** to save your history to a file[cite: 6, 10].
- Use **Delete Selected** or **Clear All…** to remove entries[cite: 6].

### A shortcut isn't working or conflicts with another app
Click the menu-bar icon → **Settings…**, click the shortcut field, and press your preferred key combination[cite: 7, 10]. Shortcuts require at least one modifier (`⌥`, `⌘`, `⇧`, `⌃`) or an F-key[cite: 7]. Click **X** beside a field to leave that action unbound[cite: 7].

---

## Privacy Policy

Text from Screen is **private by design**[cite: 10]:
- **No Data Collected:** No personal information, images, recognized text, or clipboard history is ever collected or transmitted[cite: 10].
- **100% Offline:** All OCR and barcode decoding runs locally on your Mac via Apple's Vision framework[cite: 10]. The app makes zero network connections[cite: 10].
- **Sensitive Input Protection:** Items marked as concealed/transient by password managers and text copied while Secure Input is active are automatically skipped by Clipboard Log[cite: 10].
- **Minimal Permissions:** Only **Screen Recording** (to capture screen regions) and user-selected file access (when exporting CSV via the save panel) are used[cite: 10].

---

© 2026 Chatchai Chongsakjarenkul. All rights reserved[cite: 10].
