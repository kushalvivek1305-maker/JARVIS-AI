# JARVIS Android starter

This is an Android Studio starter project for a voice-command assistant.

## Included
- Android speech recognition prompt and text-to-speech responses
- Voice or typed command entry
- Confirmation screen before opening a messaging app
- SMS composer using Android's `ACTION_SENDTO`
- WhatsApp message link
- Telegram and Instagram share intents

## Important limitations
- This starter is not a full conversational AI and does not run a permanent wake-word listener.
- It does not silently send messages. It opens the relevant app/composer; the user checks the recipient and taps Send.
- WhatsApp, Telegram, and Instagram do not provide a general public API for arbitrary personal-account DMs from a third-party Android app. Instagram share intent may not open a specific DM thread.
- For contact-name resolution, add a contact picker and request `READ_CONTACTS` at runtime. The starter accepts a phone number in the command for SMS/WhatsApp.
- Speech recognition availability and language support depend on the Android device and installed speech services.

## Example command format
- `WhatsApp to +911234567890: Hello, I will reach in ten minutes`
- `SMS to +911234567890: Please call me`
- `Telegram: Meeting starts at 5 PM`
- `Instagram: Check your message`

## Build
1. Install Android Studio on a computer.
2. Open this folder as an existing project.
3. Allow Gradle sync to finish.
4. Connect an Android phone with USB debugging enabled, or use an emulator.
5. Press Run. To create an APK, choose Build > Build Bundle(s) / APK(s) > Build APK(s).

The generated APK can then be installed on your phone. Review Android permission prompts before granting access.
