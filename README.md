# DocuChat: talk to any PDF

Ask your PDFs and page photos a question and get the matching lines with their page numbers.

## Features
- Answers from your PDF with the page number, without any AI service
- Turn photos or camera scans into a searchable PDF (Google ML Kit OCR, Android)
- Optional smart mode (Gemini, with your own API key) for harder questions, quizzes and Tamil answers
- Totals and credit calculations from mark sheets
- Recent files, dark mode, Google sign-in
- Android app and web app (reading text from photos works on Android only)

Basic search runs on the device. Sign-in needs the internet. Smart mode sends the document text to Google's Gemini API.

## Tech
Flutter, Dart, Google ML Kit OCR, Syncfusion PDF, SQLite, Firebase Auth, Gemini (optional)

## Run it
1. Create your own Firebase project and add `android/app/google-services.json`.
2. Copy `lib/firebase_web.example.dart` to `lib/firebase_web.dart` and fill in your web settings.
3. In `lib/main.dart`, replace the Google web client ID with your own.
4. Run:

```
flutter pub get
flutter run
```

Do not put API keys in the code. Paste your Gemini key inside the app when it asks.

Website repo: https://github.com/Vijayakannan10/docuchat-site
