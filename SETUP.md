# Quick Setup Guide - Random Quote Generator

## 🚀 Quick Start (5 minutes)

### Step 1: Extract the ZIP file
```bash
unzip random_quote_generator.zip
cd random_quote_generator
```

### Step 2: Get Flutter (if not installed)
If you don't have Flutter installed, download from: https://flutter.dev

### Step 3: Install Dependencies
```bash
flutter pub get
```

### Step 4: Run the App

**On Android Emulator/Device:**
```bash
flutter run
```

**On iOS Simulator/Device:**
```bash
flutter run -d ios
```

**On Web:**
```bash
flutter run -d chrome
```

That's it! 🎉

---

## ✨ App Features

✅ Displays random quotes on app startup
✅ "New Quote" button fetches a new random quote
✅ Smooth fade-in animations
✅ Clean, minimal Material Design UI
✅ 12 inspirational quotes included
✅ Shows quote text and author name

---

## 📁 What's Inside?

```
random_quote_generator/
├── lib/main.dart                 # Main app code
├── pubspec.yaml                  # Project config
├── README.md                      # Full documentation
├── SETUP.md                       # This file
├── analysis_options.yaml          # Linting config
└── .gitignore                     # Git ignore rules
```

---

## 🎯 Project Details

**App Name:** Random Quote Generator
**Framework:** Flutter
**Language:** Dart
**Min SDK:** Flutter 2.19.0+
**UI Framework:** Material Design 3

---

## 🛠️ Customization Tips

### Add More Quotes
Edit `lib/main.dart` and add to the `quotes` list:
```dart
Quote(
  text: "Your inspiring quote",
  author: "Author Name",
),
```

### Change Primary Color
Find `Color(0xFF007AFF)` in `lib/main.dart` and replace with your hex color

### Modify Animation Speed
Change `duration: const Duration(milliseconds: 500)` in the `initState()` method

---

## 🐛 Troubleshooting

**Issue:** "Flutter: command not found"
**Solution:** Add Flutter to your PATH or use the full path to flutter binary

**Issue:** "Gradle build failed on Android"
**Solution:** Run `flutter clean && flutter pub get`

**Issue:** "Pods error on iOS"
**Solution:** Run `cd ios && pod install && cd ..`

---

## ✅ Ready to Go!

Your Random Quote Generator is ready to use. Start the app and click "New Quote" to inspire yourself! 

For full documentation, see `README.md`
