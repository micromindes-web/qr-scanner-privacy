# Privacy Policy — Fast Offline QR Scanner

**App Name:** Fast Offline QR Scanner  
**Package Name:** `com.aistudio.qrscanner.hdwkzt`  
**Developer / Data Controller:** Micromindes  
**Contact Email:** [micromindes@gmail.com](mailto:micromindes@gmail.com)  
**Effective Date:** January 1, 2027  
**Last Updated:** January 1, 2027

Welcome to **Fast Offline QR Scanner** ("the App"), developed and published by **Micromindes** ("we", "us", or "our"). We are committed to protecting your personal privacy. This Privacy Policy explains how information is collected, used, shared, and protected when you download, install, and use the App, in compliance with global privacy regulations including the **General Data Protection Regulation (GDPR)**, **California Consumer Privacy Act (CCPA / CPRA)**, **Children’s Online Privacy Protection Act (COPPA)**, and the store policies of the **Google Play Store** and **Huawei AppGallery**.

Please read this Privacy Policy carefully. By installing or using the App, you agree to the practices described in this document. If you do not agree, please do not use the App.

---

## 1. About the App
**Fast Offline QR Scanner** is an offline-first utility engineered for speed, reliability, and privacy. Core features include:
* Real-time scanning and decoding of QR codes and barcodes via your device camera or selected gallery images.
* Creating custom QR codes and barcodes (URLs, plain text, Wi-Fi credentials, contacts, emails, phone numbers, SMS, and more) and saving or sharing them.
* Organizing and exporting a private, local history of scanned and generated codes stored strictly on your device.
* Displaying standard banner, interstitial, and rewarded advertisements through store-specific advertising SDKs (Google AdMob on Google Play builds; Huawei Petal Ads on Huawei AppGallery builds) to support free updates.

---

## 2. Information We Collect and Process
We follow a strict **data-minimization** principle:
* **No Accounts & No Backend Servers:** We do not require account registration, login, or sign-up. We do not operate backend servers or cloud databases.
* **No Personal Information Collected by Us:** We do not collect, store, rent, or sell personally identifiable information (PII) such as your name, email address, phone number, contacts, photos, or precise GPS location.

### A. Device Permissions Summary
You can grant, review, or revoke permissions at any time in your Android device settings:

| Permission | Scope / Build | Purpose | Data Sent to Our Servers? |
| :--- | :--- | :--- | :--- |
| `android.permission.CAMERA` | All builds | Capture real-time camera frames to scan and decode QR codes and barcodes locally on-device. | **No** (processed strictly in-memory) |
| `android.permission.INTERNET` & `ACCESS_NETWORK_STATE` | All builds | Load ads from store-specific ad SDKs, check network availability, and open external URLs or this Privacy Policy only when initiated by you. | **No** (handled by ad SDKs / browser) |
| `android.permission.WRITE_EXTERNAL_STORAGE` | Android 9 (API 28) & below only | Save generated QR code images to device storage when you explicitly tap Save. Android 10+ uses scoped storage without legacy storage permission. | **No** |
| `android.permission.VIBRATE` | All builds | Provide optional haptic vibration feedback on successful scan. | **No** |
| `com.google.android.gms.permission.AD_ID` | **Google Play builds only** | Allow Google AdMob on Android 13+ to serve ads, measure ad performance, and prevent ad fraud. Not included in Huawei AppGallery builds. | **No** (processed by Google AdMob) |

### B. Local Scan and Creation History
* **Storage:** Your scanned and generated codes (including favorites/tags) are stored locally in the App's private sandboxed database (Android SQLite / Room).
* **No Cloud Sync:** Your history never leaves your device unless you explicitly choose to export or share it.
* **Full User Control:** You can delete individual items, clear your entire history inside the App, or permanently erase all local data by clearing App storage or uninstalling the App.

---

## 3. Third-Party SDKs and Advertising Partners
To keep **Fast Offline QR Scanner** free, the App integrates store-specific third-party SDKs. **Only the advertising SDK matching your app store distribution is included in your installed APK/AAB:**

| SDK / Library | Provider | Included In | Purpose | Data Processed by SDK | Privacy Policy |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Google AdMob** (`play-services-ads`) | Google Ireland Limited / Google LLC | Google Play builds only | Serve banner, interstitial, and rewarded ads; ad measurement & fraud prevention | Advertising ID (GAID), IP address (coarse location/fraud), device model, OS version, diagnostics, ad interaction telemetry | [Google Privacy & Terms](https://policies.google.com/privacy) |
| **Huawei Petal Ads / HMS Core** (`huawei-ads`) | Huawei Services (Hong Kong) Co., Limited | Huawei AppGallery builds only | Serve banner, interstitial, and rewarded ads on HMS devices | Open Advertising Identifier (OAID), network status, carrier/region, language, device brand/model, screen size, ad interaction telemetry | [Huawei Petal Ads Privacy](https://developer.huawei.com/consumer/en/doc/HMSCore-Guides/petal-ads-privacy-statement-0000001050064978) |
| **Google ML Kit Barcode Scanning** | Google LLC | All builds | On-device barcode and QR code decoding | Camera frames / selected images processed **100% locally on-device**; scanned content is not sent to our servers | [Google Privacy & Terms](https://policies.google.com/privacy) |
| **ZXing Core** | Open Source (Apache 2.0) | All builds | On-device QR code and barcode generation | Input text/data processed **100% locally on-device**; no network access | Local open-source library |

### Managing Ad Personalization & Opt-Out
You can reset your advertising ID or opt out of personalized advertising at any time in your device settings:
* **Android / Google:** `Settings > Google > Ads > Delete advertising ID` or `Opt out of Ads Personalization`.
* **Huawei (HMS):** `Settings > Privacy > Ads and Privacy > Disable Personalized Ads` / `Reset Ad ID`.

---

## 4. Google Play Data Safety & Data Deletion
* **No User Account:** Because **Fast Offline QR Scanner** does not offer user accounts or cloud storage, there is no server-side account or personal profile to delete.
* **Deleting Local Data:** To delete all data stored by the App on your device, open the App's **History / Settings** and select **Clear History**, or go to Android **Settings > Apps > Fast Offline QR Scanner > Storage > Clear Data**, or uninstall the App.
* **Ad Partner Data:** Any device-level advertising telemetry collected by Google AdMob or Huawei Petal Ads is governed by their respective retention and deletion policies.

---

## 5. Third-Party Links & Scanned Content
When you scan a QR code or barcode containing an external website URL, phone number, email address, Wi-Fi configuration, or map location, **Fast Offline QR Scanner** displays the decoded content so you can decide whether to open it. We do not control and are not responsible for the privacy practices, security, or content of third-party websites or external services you choose to visit. Always verify unfamiliar links before opening them.

---

## 6. Children’s Privacy (COPPA)
**Fast Offline QR Scanner** is not directed to children under the age of 13 (or the minimum age required for digital consent in your country). We do not knowingly collect personal information from children. Because we do not operate backend user databases, we do not retain any personal child data. If you believe a child's data was inadvertently processed through a third-party ad network, please contact us at [micromindes@gmail.com](mailto:micromindes@gmail.com).

---

## 7. Security, Data Retention & International Transfers
* **Local Sandboxing:** Local scan and creation history is protected by Android's private application sandbox, isolating it from other apps on your device.
* **Encrypted Transit:** Outbound network connections (such as ad requests or user-initiated web links) are secured via **HTTPS / TLS**.
* **Retention:** Local history remains on your device only until you delete it or uninstall the App. We retain zero copies on any server.
* **International Transfers:** We do not transfer your data internationally. Third-party advertising partners (Google and Huawei) may process standard ad telemetry on servers outside your country under their respective legal transfer safeguards (such as Standard Contractual Clauses).

---

## 8. Your Privacy Rights (GDPR & CCPA / CPRA)
Depending on your jurisdiction (including the EEA/UK under GDPR and California under CCPA/CPRA), you have the right to:
1. **Access & Portability:** View, copy, export (plain text/share), or inspect your scan and creation history directly inside the App.
2. **Erasure / Deletion:** Delete individual records, clear all history inside the App, or uninstall the App to permanently erase all local data.
3. **Opt-Out of Targeted Advertising / Sharing:** Restrict or reset your advertising identifier (GAID/OAID) in your device settings as outlined in Section 3.
4. **Non-Discrimination:** We will never deny core scanning features or discriminate against you for exercising your privacy rights.

---

## 9. First-Launch Consent (Huawei AppGallery & Store Compliance)
On first launch, **Fast Offline QR Scanner** displays a mandatory Privacy & Data Security Agreement dialog before initializing scanning or advertising features. You may:
* Tap **Agree & Let's Go** to accept this Privacy Policy and use the App.
* Tap **View Full Privacy Policy** to read this document online.
* Tap **Decline & Exit** to close the App immediately without initializing optional services.

Camera permission is requested only when you actively open the Scanner screen.

---

## 10. Changes to This Privacy Policy
We may update this Privacy Policy periodically to reflect app improvements, SDK changes, or legal requirements. Any updates will be published on this page with an updated **Last Updated** date. Continued use of the App after changes take effect constitutes acceptance of the revised policy.

---

## 11. Contact Us
If you have any questions, privacy requests, or concerns regarding **Fast Offline QR Scanner**, please contact:

* **Developer:** Micromindes
* **Email:** [micromindes@gmail.com](mailto:micromindes@gmail.com)
* **Privacy Portal / Repository:** [https://github.com/micromindes-web/qr-scanner-privacy](https://github.com/micromindes-web/qr-scanner-privacy)
