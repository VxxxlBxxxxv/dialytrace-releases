# DialyTrace Privacy Policy

Last updated: 2026-07-07

DialyTrace is an offline-first dialysis diary. It is designed to help patients and caregivers record dialysis sessions, weight, blood pressure, symptoms, notes, backups and exports on the user's own device.

This policy explains what data DialyTrace stores, what it does not collect, and what happens when the user chooses to export or share a file.

## 1. Summary

DialyTrace does not use accounts, advertising, analytics SDKs or a developer server.

Your diary data is stored locally on your device. DialyTrace does not automatically send your dialysis records, health information, device identifiers, usage analytics or crash reports to the developer.

If you choose to export, back up or share your data, Android opens the system share/save flow. You decide which app, file location or recipient receives the exported file.

## 2. Data stored by the app

DialyTrace may store the following information that you enter manually:

- dialysis session date and time;
- pre-session and post-session weight;
- dry weight;
- blood pressure readings;
- pulse, if entered;
- symptoms, if selected;
- free-text notes;
- export markers and backup/export metadata needed for app functionality.

This information can be sensitive health information. It is stored locally in the app's storage on your device.

## 3. Data not collected by the developer

DialyTrace currently does not collect or transmit the following data to the developer:

- account or profile data;
- email address or phone number;
- health records from your device;
- analytics events;
- advertising identifiers;
- precise or approximate location;
- contacts;
- photos, videos or audio;
- payment information;
- crash logs through a third-party crash reporting service.

DialyTrace has no advertising SDK, no analytics SDK and no cloud sync in the current version.

## 4. Local storage

DialyTrace stores diary entries locally so the app can work offline. Entries are kept in the app's private storage as per-month files; earlier versions kept them in a single local store, and after an update the app migrates existing entries to the per-month files without deleting the previous local copy. If you delete entries inside the app, those entries are removed from the local diary. If you uninstall the app or clear its storage, local app data may be removed by Android.

Because DialyTrace does not currently run a developer server or user account system, the developer does not have a remote copy of your diary and cannot restore data that only existed on your device.

## 5. Backup, export and sharing

DialyTrace can create backup/export files, such as JSON or text/markdown reports. These files may contain the health information you entered into the diary.

When you use export, backup or share features:

- the file is created locally by the app;
- Android shows a system share/save dialog;
- you choose where to save or send the file;
- the receiving app or service is controlled by its own privacy policy and security practices.

Do not share exported files in public issue trackers, public chats or public comments. If you send a report to a doctor, caregiver or support channel, check that the channel is appropriate for sensitive health information.

## 6. Support and feedback

The public project issue tracker is intended for app bugs, installation problems and feature requests. Do not post personal medical data there.

Good public feedback:

- "The export button does not open on Android 14."
- "I need a way to record session duration."
- "The weight field is hard to read on a small screen."

Unsafe public feedback:

- full dialysis schedules;
- personal health records;
- names, phone numbers, addresses or clinic identifiers;
- exported diary files containing real medical history.

## 7. Children

DialyTrace is not designed for children and is not directed to children. The intended users are adult patients and caregivers.

## 8. Advertising and monetization

DialyTrace currently has no ads, no advertising SDK and no sale of user data.

If monetization is added later, the privacy policy and store declarations must be updated before release.

## 9. Third-party services

DialyTrace is built with React Native and Expo libraries. In the current offline-first version, the app does not use a developer backend for diary data.

If future versions add cloud sync, crash reporting, analytics, payments or support forms, this policy and the Google Play Data safety declaration must be updated before publication.

## 10. User control

You control the diary data stored in DialyTrace:

- add, edit or delete sessions in the app;
- export or back up files only when you choose to do so;
- delete local app data by uninstalling the app or clearing app storage in Android settings.

## 11. Contact and support

Use the project support page for non-medical app support:

- Support: `docs/support.md`
- Feedback: `docs/feedback.md`
- Public project repository: https://github.com/VxxxlBxxxxv/dialytrace-releases

Do not use DialyTrace support channels for emergency medical questions. For medical advice, diagnosis or treatment, contact a qualified healthcare professional.
