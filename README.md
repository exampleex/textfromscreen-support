# Text from Screen — Support

**Text from Screen** is a lightweight macOS menu-bar app that turns anything on your screen—PDFs, photos, videos, scanned pages, or unselectable text—into copyable text instantly using Apple's built-in Vision engine.

- **Version:** 1.0
- **Requirements:** macOS 14.0 or later
- **Privacy:** 100% offline. No accounts, no analytics, no data collection.

---

## Need Help or Found a Bug?

- **Email:** [chatchai.hx9@gmail.com](mailto:chatchai.hx9@gmail.com)
- **GitHub Issues:** Open an issue in the **Issues** tab above with your macOS version and a brief description of what happened.

---

## Quick Start & Default Shortcuts

Text from Screen lives quietly in your menu bar with no Dock icon. Look for the `text.viewfinder` icon near the top-right of your screen.

| Action | Default Shortcut | Description |
| :--- | :---: | :--- |
| **Capture Text** | `⇧⌘2` | Drag over any text on screen to copy it to your clipboard. |
| **Read QR / Bar Code** | `⇧⌘1` | Drag over a QR code or barcode to decode and copy its payload. |
| **Clipboard History** | `⌥S` | Open the floating History panel (holds up to 10,000 entries). |
| **Clipboard Log** | `⌥1` | Toggle saving text you copy in any app into History. |
| **Recognition Log in History** | `⌥2` | Toggle saving OCR and barcode captures into History. |

*All five shortcuts can be rebound or cleared in **Menu Bar Icon → Settings…**. Press `Esc` or right-click during a capture to cancel.*

---

## Troubleshooting & FAQ

### Capture does nothing when I drag over text
macOS requires **Screen Recording** permission so the app can read pixels from your display.
1. Open **System Settings → Privacy & Security → Screen Recording**.
2. Enable **Text from Screen**.
3. Quit and relaunch **Text from Screen** from the menu bar.

### Which languages are supported?
Auto Detect is enabled by default and supports **15 languages**: English, French, Italian, German, Spanish, Portuguese, Chinese (Simplified and Traditional), Korean, Thai, Japanese, Russian, Vietnamese, Arabic, and Arabic (Najdi). You can pin a specific language from the menu bar under **Recognition Language**.

### Which QR and barcode formats are supported?
QR, Aztec, Data Matrix, PDF417, EAN-13, EAN-8, UPC, Code 128, Code 39, Code 93, ITF, and GS1.

### How do I export or clear my history?
Open **History** (`⌥S`):
- **Double-click** any row to copy it again.
- Click **Export CSV…** to save your history to a file.
- Use **Delete Selected** or **Clear All…** to remove entries.

### A shortcut isn't working or conflicts with another app
Click the menu-bar icon → **Settings…**, click the shortcut field, and press your preferred key combination. Shortcuts require at least one modifier (`⌥`, `⌘`, `⇧`, `⌃`) or an F-key. Click **X** beside a field to leave that action unbound.

---

## Privacy Policy

Text from Screen is **private by design**:
- **No Data Collected:** No personal information, images, recognized text, or clipboard history is ever collected or transmitted.
- **100% Offline:** All OCR and barcode decoding runs locally on your Mac via Apple's Vision framework. The app makes zero network connections.
- **Sensitive Input Protection:** Items marked as concealed/transient by password managers and text copied while Secure Input is active are automatically skipped by Clipboard Log.
- **Minimal Permissions:** Only **Screen Recording** (to capture screen regions) and user-selected file access (when exporting CSV via the save panel) are used.

---

© 2026 Chatchai Chongsakjarenkul. All rights reserved.
