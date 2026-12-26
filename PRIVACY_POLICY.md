# Privacy Policy — InsightClipper Pro (Chrome & Edge Extension)

**Last Updated**: December 2026  
**Developer**: Yang M. (yangmaday)  
**Project Repository**: https://github.com/282828828/xingtu-insight-showcase

## 1. Zero Data Collection (100% Local Processing)
**InsightClipper Pro** operates **100% locally inside your browser**. We do **not** collect, transmit, store, sell, or share any personal information, browsing history, webpage contents, extracted tables/reviews, or usage analytics to any external server.

## 2. How Permissions Are Used
The extension requests only the minimum permissions required for user-initiated extraction:
- **`activeTab`**: Grants temporary read access to the currently active tab *only* when you explicitly click the extension icon and press "Extract Page". The extension never monitors tabs in the background.
- **`scripting`**: Injects a local, self-contained extraction function into the active tab solely to read visible HTML tables, reviews, or user-specified CSS selectors on demand. No remote code is ever downloaded or executed.
- **`storage`**: Saves your local UI language preference (`EN` / `中文`) and optional offline Pro license key inside Chrome/Edge `chrome.storage.local`.

## 3. Third-Party Services
InsightClipper Pro does not embed third-party trackers, ad networks, or remote API calls. All CSV, JSON, and Markdown exports are generated locally in browser memory via `Blob` URLs and saved directly to your device.

## 4. Contact
If you have any questions about this Privacy Policy, please open an issue on [GitHub](https://github.com/282828828/xingtu-insight-showcase/issues).
