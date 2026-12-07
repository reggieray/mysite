Title: "DroidRules: Device Automation Privacy Policy"
Intro: "Privacy Policy for the DroidRules: Device Automation app."
NoIndex: true
SitemapItem: false
---
**Privacy Policy**

This privacy policy is applicable to the DroidRules: Device Automation app for mobile devices, together with any related services operated by Regis (collectively, the "Application"). Regis is hereinafter referred to as the "Service Provider".

**Data Controller Information**

Regis acts as the Data Controller responsible for the processing of your personal data.

*   Name: Regis
*   Address: 100 Suffolk Street Queensway, Aston Place, Birmingham, B1 1FJ, United Kingdom
*   Email: admin@matthewregis.dev

**What information does the Application obtain and how is it used?**

The Application does not require user registration or an account, and is engineered to operate **local-first on your device** with zero developer servers, zero advertising SDKs, and zero developer analytics or crash-reporting SDKs.

Depending on the automation rules you create and the optional Android permissions you grant, the Application processes and stores the following data strictly locally on your device inside its private SQLite (Room) database (`droid_rules.db`) and DataStore preferences (`droid_rules_prefs`):

*   **Automation Rules, Variables & Preferences:** Your rule configurations (triggers, constraints, actions, optional rule folders, Quick Settings tile assignments for Slots 1–4), active mode, theme/accent preferences, and persistent custom variables (`{{var.*}}`).
*   **Encrypted Secrets Vault (`{{secret.*}}`):** Any optional webhook tokens or API keys you choose to store in the Secrets Vault are encrypted at rest on your device using **AES-256-GCM backed by Android Keystore** (`AndroidKeyStore`), automatically redacted from execution debug traces, and excluded from manual JSON rule exports.
*   **Execution & Activity Logs:** Rule run timestamps, statuses (`Success`, `Skipped`, `Failed`), constraint/branch trace summaries, and optional local HTTP webhook trace details (with sensitive auth headers redacted), retained locally for up to **30 days or 1,000 entries** before automatic pruning.
*   **Optional Android OS Permissions (Requested Strictly Inline When Used):**
    *   **Notification Listener Access (`BIND_NOTIFICATION_LISTENER_SERVICE`):** Evaluated strictly on-device only if you configure an **App Notification** trigger (with optional keyword filter) or **Dismiss Notification** action.
    *   **Foreground Location (`ACCESS_FINE_LOCATION` / `ACCESS_COARSE_LOCATION`):** Requested inline only when you configure a **Wi-Fi SSID** trigger or connectivity constraint because Android requires foreground location permission to read the connected Wi-Fi network name (SSID). The Application does **not** declare or use background location (`ACCESS_BACKGROUND_LOCATION`) or GPS tracking. Offline **Sunrise / Sunset** triggers calculate solar times locally using built-in city presets or manually entered coordinates.
    *   **Calendar Access (`READ_CALENDAR`):** Evaluated strictly on-device only if you create a **Calendar Event** trigger or **Calendar Meeting** constraint to read local meeting busy times.
    *   **Bluetooth (`BLUETOOTH_CONNECT` / `BLUETOOTH`), NFC (`NFC`), Audio, Display, Alarms & Device Controls (`POST_NOTIFICATIONS`, `ACCESS_NOTIFICATION_POLICY`, `SYSTEM_ALERT_WINDOW`, `WRITE_SETTINGS`, `SCHEDULE_EXACT_ALARM`, `MODIFY_AUDIO_SETTINGS`, `VIBRATE`, `SET_ALARM`):** Used solely on-device to detect hardware/system events and execute the local automation actions you configure.
*   **Optional User-Configured HTTP Webhooks (`INTERNET` & `ACCESS_NETWORK_STATE`):** Network permissions are used solely for Google Play Billing and for optional **HTTP Webhook** actions that you explicitly configure to contact third-party or self-hosted endpoints of your own choosing (such as Home Assistant or webhook receivers). The Service Provider does not receive, proxy, or log your webhook payloads or responses.
*   **User-Initiated JSON Backups (`Export JSON` / `Import JSON`):** Saved or imported solely via Android's Storage Access Framework at the location you choose (`droidrules-backup-YYYYMMDD.json`). Secrets Vault entries are never included in JSON exports. Standard Android device backup (`allowBackup="true"`) may also back up eligible local app storage to your personal Google account if enabled in your Android system settings.

The Service Provider does not operate external user databases to collect or store your personal information. Optional **DroidRules Pro** lifetime in-app purchases (`droidrules_pro_lifetime`) are processed and restored locally on-device through the Google Play Store app via **Google Play Billing**, as described below.

**Legal basis for processing your personal data**

Where the GDPR / UK GDPR applies, the Service Provider relies on one or more lawful bases to process your personal data:

*   Contract performance: processing necessary to provide on-device Application features requested by you and to verify or restore optional Google Play in-app purchases.
*   Consent: where you explicitly grant optional Android OS permissions (such as Notification Access, Foreground Wi-Fi SSID Location, Calendar Access, Post Notifications, Display Over Other Apps, Modify System Settings, or Do Not Disturb Access) or configure outbound HTTP Webhook rules. You may withdraw consent or revoke permissions at any time in your Android Settings or inside the Application without affecting processing that occurred prior to withdrawal.
*   Legitimate interests: preventing purchase fraud and validating genuine app licensing through Google Play platform checks.
*   Legal obligation: to comply with applicable laws, accounting, tax, or regulatory obligations.

**Cookies and similar technologies**

The Application does not include advertising SDKs, analytics trackers, crash-reporting SDKs, or browser cookies. When you initiate or restore an optional in-app purchase, Google Play Services / Google Play Store may use platform security and entitlement tokens on your device to verify purchase ownership.

**Automated decision-making and profiling**

The Service Provider does not perform automated decision-making or profiling that produces legal or similarly significant effects concerning you. All rules, triggers, constraints, IF/ELSE branches, and Activity insights execute deterministically on-device based strictly on rules you configure.

**What information does the Application collect automatically?**

Because the Application includes no third-party advertising (no AdMob) or analytics/telemetry SDKs, the Application does not automatically transmit usage telemetry, crash logs, advertising IDs, or local automation rules to the Service Provider over the internet.

If you choose to purchase or restore **DroidRules Pro** (`droidrules_pro_lifetime`), Google Play Billing delegates checkout and entitlement verification to the Google Play Store app on your device. During billing or purchase restoration, Google Play Services may automatically process transaction tokens, order status, and device/account integrity signals under Google's own Privacy Policy.

**Does the Application collect precise real time location information of the device?**

This Application does not collect, track, or transmit your device's GPS location to the Service Provider or third parties. Android requires foreground location permission (`ACCESS_FINE_LOCATION`) only if you opt in to reading your connected Wi-Fi SSID locally on-device for Wi-Fi rules; no background location permission is requested or used.

**Does the Application use Artificial Intelligence (AI) technologies?**

The Application does not use Artificial Intelligence (AI) technologies to process your data or provide features.

**Do third parties see and/or have access to information obtained by the Application?**

Your locally stored automation rules, variables, Keystore secrets, execution logs, notifications, and calendar data are never transmitted to the Service Provider or third parties — **except** when you explicitly configure an **HTTP Webhook** action to send data to a destination URL you choose, or when you manually export and share a JSON backup file. Additionally, purchase and entitlement verification data handled by Google Play Services / Google Play Billing for optional in-app purchases is processed externally by Google. Below is the link to the Privacy Policy of the third-party service provider used for in-app billing:

*   [Google Play Services](https://www.google.com/policies/privacy/)

Where the GDPR applies, the Service Provider relies on Google's Data Processing Terms and platform safeguards for Google Play Billing processing.

**International Data Transfers**

Because the Service Provider does not operate external backend servers, your automation rules, secrets, and logs remain on your device unless you send a user-configured HTTP Webhook to an external service of your choice. For optional Google Play Billing transactions, Google LLC / Google Ireland Limited may transfer and process transaction or entitlement data outside the United Kingdom or European Economic Area (EEA) using approved transfer mechanisms under UK GDPR / GDPR Chapter V, including Adequacy Regulations / EU-US & UK-US Data Bridge and Standard Contractual Clauses (SCCs).

**What are my opt-out rights?**

You can stop all local automation processing at any time by:

*   Toggling the master switch **OFF** at the top of the DroidRules Rules screen or disabling individual rules;
*   Revoking any Android runtime or special permission (Notification Access, Location for Wi-Fi SSID, Calendar, Alarms & Reminders, Display Over Other Apps, Modify System Settings, or Do Not Disturb Access) in Android System Settings or from **Settings -> Permissions Dashboard**;
*   Deleting rules, custom variables, Secrets Vault entries, clearing the Activity Log, or uninstalling the Application.

To request information, withdraw consent, or exercise any of your rights, contact the Service Provider at admin@matthewregis.dev.

**What is the data retention policy and how can you manage your information?**

Automation rules, preferences, custom variables, and encrypted Keystore secrets remain on your device until you delete them or uninstall the Application. Local execution logs in the Activity Log are automatically pruned after **30 days** or **1,000 entries** (whichever comes first), and can be cleared immediately at any time. Any transaction records processed by Google Play Billing are retained by Google in accordance with Google's retention schedules and applicable financial/tax compliance laws.

**Data Deletion**

Because the Service Provider does not maintain user accounts or developer-hosted databases for the Application, you have full direct control over deletion on your device:

*   Delete individual rules, persistent `{{var.*}}` variables, or `{{secret.*}}` vault entries inside the Application;
*   Tap **Clear** in the **Activity** tab to permanently erase local execution logs and HTTP debug traces;
*   Uninstall the Application to permanently delete its private SQLite database, DataStore preferences, and Android Keystore encryption keys;
*   Delete any manually exported `droidrules-backup-*.json` files from your device storage using your file manager (and disable/clear Android device backup in Android System Settings if desired).

For any data protection inquiries, contact admin@matthewregis.dev.

**How does the Application address children's privacy?**

The Application is not intended for children under 13 years of age, or where a higher age of digital consent is established under applicable law. The Service Provider does not knowingly solicit data from children or market the Application to them.

If you are a parent or guardian and believe your child has provided personal information, please contact the Service Provider (admin@matthewregis.dev) so that appropriate action can be taken.

**How is your information kept secure?**

The Application stores data inside Android's private application sandbox, encrypts Secrets Vault values using AES-256-GCM backed by **Android Keystore**, masks sensitive authorization headers and `{{secret.*}}` placeholders in local debug logs, excludes secrets from JSON exports, and supports HTTPS/TLS for user-configured webhooks and Google Play Billing. However, no physical device storage or electronic transmission method is 100% secure against compromised devices, insecure `http://` webhook endpoints chosen by the user, or unencrypted JSON rule files you choose to export and share.

**Data Breach Notification**

In the event of a personal data breach that poses a risk to your rights and freedoms, the Service Provider will notify the relevant supervisory authority within 72 hours of becoming aware of the breach, and notify affected users where required by applicable law.

**How will you be informed of changes to this Privacy Policy?**

The Service Provider may update this Privacy Policy from time to time by posting an updated version on this page with a revised effective date.

This privacy policy is effective as of 2026-12-07

**What are your GDPR / UK GDPR data protection rights?**

Under the GDPR and UK GDPR, you have the following rights:

*   Right of Access: You can request access to your personal data.
*   Right to Rectification: You can request correction of inaccurate data.
*   Right to Erasure: You can request deletion of your personal data (the "right to be forgotten").
*   Right to Restrict Processing: You can request that the Data Controller limits how they use your data.
*   Right to Data Portability: You can request a copy of your data in a structured, commonly used, machine-readable format (which DroidRules also provides locally via JSON rule export).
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
