Title: "NotiVault: Notification Vault Privacy Policy"
Intro: "Privacy Policy for the NotiVault: Notification Vault app."
NoIndex: true
SitemapItem: false
---
**Privacy Policy**

This privacy policy is applicable to the NotiVault: Notification Vault app for mobile devices, together with any related services operated by Regis (collectively, the "Application"). Regis is hereinafter referred to as the "Service Provider".

**Data Controller Information**

Regis acts as the Data Controller responsible for the processing of your personal data.

*   Name: Regis
*   Address: 100 Suffolk Street Queensway, Aston Place, Birmingham, B1 1FJ, United Kingdom
*   Email: admin@matthewregis.dev

**What information does the Application obtain and how is it used?**

The Application does not require user registration or an account, and is engineered to operate **100% offline**. The Android `INTERNET` and `ACCESS_NETWORK_STATE` permissions are explicitly removed from the Application's manifest, and Android cloud Auto Backup (`allowBackup`) is disabled.

When you grant Android **Notification Access** (`NotificationListenerService`) and optional device permissions, the Application processes and stores the following data strictly locally on your device:

*   **Notification History & Cached Media:** Captured notification titles, message text, timestamps, source app package names/labels, categories, and associated notification icons/images stored inside the Application's private SQLite (Room) database and app-private storage.
*   **User Preferences & Filtering Rules:** App Silence rules, Group-Chat Burst Shield settings, VIP Contact Exceptions, Quiet Hours, Focus Mode settings, Scheduled Digest / Daily Recap schedules, theme selection, and retention settings stored locally on your device.
*   **Optional Biometric / Device Lock (`USE_BIOMETRIC` / `USE_FINGERPRINT`):** Used solely on-device via the Android Biometric API (alongside `FLAG_SECURE` screen-capture protection when enabled) to lock access to your vault. The Application never accesses, collects, or stores raw biometric templates.
*   **Optional Notifications (`POST_NOTIFICATIONS`):** Used locally with Android's `AlarmManager` to deliver Pro snooze reminders, Scheduled Digest summaries, and optional Daily Recaps.
*   **User-Initiated Exports & Backups:** When you choose to export or restore a CSV, JSON, PDF, or ZIP backup, Android's Storage Access Framework saves or reads the file solely at the location you select.

The Service Provider does not operate external servers or developer-hosted user databases to collect or store your personal information. However, optional **NotiVault Pro** lifetime in-app purchases (`notivault_pro_lifetime`) are processed and restored locally on-device through the Google Play Store app via **Google Play Billing**, as described below.

**Legal basis for processing your personal data**

Where the GDPR / UK GDPR applies, the Service Provider relies on one or more lawful bases to process your personal data:

*   Contract performance: processing necessary to provide on-device Application features requested by you and to verify or restore optional Google Play in-app purchases.
*   Consent: where you explicitly grant optional Android OS permissions (such as Notification Access, Post Notifications, or Biometric Lock). You may withdraw consent or revoke permissions at any time in your Android Settings or inside the Application without affecting processing that occurred prior to withdrawal.
*   Legitimate interests: preventing purchase fraud and validating genuine app licensing through Google Play platform checks.
*   Legal obligation: to comply with applicable laws, accounting, tax, or regulatory obligations.

**Cookies and similar technologies**

The Application does not include advertising SDKs, analytics trackers, crash-reporting SDKs, or browser cookies. When you initiate or restore an optional in-app purchase, Google Play Services / Google Play Store may use platform security and entitlement tokens on your device to verify purchase ownership.

**Automated decision-making and profiling**

The Service Provider does not perform automated decision-making or profiling that produces legal or similarly significant effects concerning you. All filtering, Silence Rules, Burst Shield cooldowns, VIP exceptions, Quiet Hours, Focus Mode suppression, and Trends analytics run deterministically on-device based strictly on rules you configure.

**What information does the Application collect automatically?**

Because the Application removes `INTERNET` permissions and includes no third-party advertising (no AdMob) or analytics SDKs, the Application does not automatically transmit usage telemetry, crash logs, advertising IDs, or notification contents over the internet.

If you choose to purchase or restore **NotiVault Pro** (`notivault_pro_lifetime`), Google Play Billing delegates checkout and entitlement verification to the Google Play Store app on your device. During billing or purchase restoration, Google Play Services may automatically process transaction tokens, order status, and device/account integrity signals under Google's own Privacy Policy.

**Does the Application collect precise real time location information of the device?**

This Application does not gather precise or approximate information about the location of your mobile device.

**Does the Application use Artificial Intelligence (AI) technologies?**

The Application does not use Artificial Intelligence (AI) technologies to process your data or provide features.

**Do third parties see and/or have access to information obtained by the Application?**

Your locally stored notifications, images, App Rules, and usage trends are never transmitted to the Service Provider or third parties unless you explicitly choose to export and share a backup file yourself. Only purchase and entitlement verification data handled by Google Play Services / Google Play Billing for optional in-app purchases is processed externally by Google. Below is the link to the Privacy Policy of the third-party service provider used for in-app billing:

*   [Google Play Services](https://www.google.com/policies/privacy/)

Where the GDPR applies, the Service Provider relies on Google's Data Processing Terms and platform safeguards for Google Play Billing processing.

**International Data Transfers**

Because the Service Provider does not operate external backend servers, your notification vault data stays locally on your device. For optional Google Play Billing transactions, Google LLC / Google Ireland Limited may transfer and process transaction or entitlement data outside the United Kingdom or European Economic Area (EEA) using approved transfer mechanisms under UK GDPR / GDPR Chapter V, including Adequacy Regulations / EU-US & UK-US Data Bridge and Standard Contractual Clauses (SCCs).

**What are my opt-out rights?**

You can stop all local notification capture and data processing at any time by:

*   Revoking **Notification Access** for NotiVault in Android System Settings (`Special app access -> Notification access`);
*   Disabling **Biometric Lock**, **Daily Recap**, **Scheduled Digest**, or **Focus Mode** inside the Application's Settings;
*   Deleting saved records in Settings or uninstalling the Application.

To request information, withdraw consent, or exercise any of your rights, contact the Service Provider at admin@matthewregis.dev.

**What is the data retention policy and how can you manage your information?**

By default on the Free tier, notification history is retained locally for 7 days and automatically pruned afterward (configurable up to Forever with NotiVault Pro). Local records, cached notification images, and rules remain strictly on your device until automatically pruned by your chosen retention window, manually deleted by you, or removed upon uninstalling the Application. Any transaction records processed by Google Play Billing are retained by Google in accordance with Google's retention schedules and applicable financial/tax compliance laws.

**Data Deletion**

Because the Service Provider does not maintain user accounts or developer-hosted databases for the Application, you have full direct control over deletion on your device:

*   Swipe away or delete individual captured notifications inside the Application;
*   Clear all stored notification logs immediately inside **Settings -> Data Management**;
*   Uninstall the Application to permanently delete its private SQLite database and cached images;
*   Delete any manually exported CSV, JSON, PDF, or ZIP backup files from your device storage using your file manager.

For any data protection inquiries, contact admin@matthewregis.dev.

**How does the Application address children's privacy?**

The Application is not intended for children under 13 years of age, or where a higher age of digital consent is established under applicable law. The Service Provider does not knowingly solicit data from children or market the Application to them.

If you are a parent or guardian and believe your child has provided personal information, please contact the Service Provider (admin@matthewregis.dev) so that appropriate action can be taken.

**How is your information kept secure?**

The Application removes network permissions (`INTERNET` and `ACCESS_NETWORK_STATE`), disables Android cloud Auto Backup, stores records exclusively inside Android's private application sandbox, and includes optional Biometric App Lock with `FLAG_SECURE` screen-capture protection. Optional Google Play Billing relies on Google Play Services' encrypted transport (HTTPS/TLS). However, no physical device storage or electronic method is 100% secure against compromised devices or unlocked backups you manually share.

**Data Breach Notification**

In the event of a personal data breach that poses a risk to your rights and freedoms, the Service Provider will notify the relevant supervisory authority within 72 hours of becoming aware of the breach, and notify affected users where required by applicable law.

**How will you be informed of changes to this Privacy Policy?**

The Service Provider may update this Privacy Policy from time to time by posting an updated version on this page with a revised effective date.

This privacy policy is effective as of 2026-11-30

**What are your GDPR / UK GDPR data protection rights?**

Under the GDPR and UK GDPR, you have the following rights:

*   Right of Access: You can request access to your personal data.
*   Right to Rectification: You can request correction of inaccurate data.
*   Right to Erasure: You can request deletion of your personal data (the "right to be forgotten").
*   Right to Restrict Processing: You can request that the Data Controller limits how they use your data.
*   Right to Data Portability: You can request a copy of your data in a structured, commonly used, machine-readable format (which NotiVault Pro also provides locally via CSV/JSON/ZIP export).
*   Right to Object: You can object to processing based on legitimate interests or direct marketing at any time.
*   Right to Withdraw Consent: Where processing is based on your consent, you may withdraw it at any time.
*   Rights Regarding Automated Decision-Making: You have rights related to automated decisions that affect you.

If you believe your data protection rights have been violated, you have the right to lodge a complaint with your local Data Protection Authority: [https://edpb.ec.europa.eu/about-edpb/members_en](https://edpb.ec.europa.eu/about-edpb/members_en)

If you are located in the United Kingdom, you may contact the Information Commissioner's Office at [https://ico.org.uk](https://ico.org.uk)

**What are your California privacy rights (CCPA/CPRA)?**

If you are a resident of California, the California Consumer Privacy Act (CCPA) and the California Privacy Rights Act (CPRA) provide you with additional rights regarding your personal information:

*   Right to Know, Right to Delete, Right to Correct, Right to Opt-Out of Sale/Sharing, Right to Limit Use of Sensitive Personal Information, and Right to Non-Discrimination.

The Service Provider does not sell or share personal information as defined under the CCPA/CPRA. To exercise any of these rights, please contact the Service Provider at admin@matthewregis.dev.

**How can you contact the Data Controller?**

If you have any questions regarding privacy while using the Application, please contact the Service Provider via email at admin@matthewregis.dev. The Service Provider will respond within one month of receiving your request as permitted by applicable law.
