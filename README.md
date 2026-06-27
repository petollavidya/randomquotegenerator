# Random Quote Generator

A clean and minimal Flutter app that displays random motivational quotes. Perfect for daily inspiration!

## Features

✨ **Random Quote Display** - Get a new random quote every time you open the app
🎯 **New Quote Button** - Click the button to instantly fetch a new quote
👤 **Author Attribution** - Each quote displays the author's name
🎨 **Clean UI** - Minimal and elegant design for better readability
✅ **Smooth Animations** - Fade-in animations when displaying new quotes

## Screenshots

The app displays:
- A beautiful quote card with text and author
- A "New Quote" button with refresh icon
- Smooth fade-in transitions when loading new quotes
- Clean, modern Material Design UI

## Getting Started

### Prerequisites

- Flutter SDK installed ([Download here](https://flutter.dev/docs/get-started/install))
- Dart SDK (comes with Flutter)
- Android Studio, Xcode, or Visual Studio Code with Flutter extensions

### Installation

1. **Clone or Extract the Project**
   ```bash
   unzip random_quote_generator.zip
   cd random_quote_generator
   ```

2. **Get Dependencies**
   ```bash
   flutter pub get
   ```

3. **Run the App**
   ```bash
   flutter run
   ```

### Running on Different Platforms

**Android:**
```bash
flutter run -d android
```

**iOS:**
```bash
flutter run -d ios
```

**Web:**
```bash
flutter run -d chrome
```

## Project Structure

```
random_quote_generator/
├── lib/
│   └── main.dart           # Main app file with all logic
├── pubspec.yaml            # Project dependencies
└── README.md               # This file
```

## How It Works

1. **Quote Model**: The app uses a `Quote` class to store quote text and author
2. **Quote List**: 12 inspirational quotes are stored in a list
3. **Random Selection**: The `getRandomQuote()` method randomly selects a quote
4. **State Management**: Uses `StatefulWidget` to manage current quote and animations
5. **Animations**: Implements fade-in animation for smooth transitions

## Quotes Included

The app comes with 12 famous quotes from:
- Steve Jobs
- John Lennon
- Eleanor Roosevelt
- Albert Einstein
- Winston Churchill
- Theodore Roosevelt
- And more...

## Customization

### Add More Quotes

Open `lib/main.dart` and add to the `quotes` list:

```dart
Quote(
  text: "Your quote here",
  author: "Author Name",
),
```

### Change Colors

Modify the color codes in `main.dart`:
- Primary color: `Color(0xFF007AFF)` (Blue)
- Background: `Color(0xFFF5F5F5)` (Light Gray)

### Adjust Animation Speed

Change the duration in `initState()`:
```dart
_animationController = AnimationController(
  duration: const Duration(milliseconds: 500),  // Change this value
  vsync: this,
);
```

## Troubleshooting

**App won't run?**
- Run `flutter clean` and then `flutter pub get`
- Ensure Flutter SDK is properly installed
- Check that your device/emulator is connected

**Quotes not updating?**
- Ensure you're clicking the "New Quote" button
- Hot reload (R) or restart (r) the app

## Dependencies

- **flutter**: Core Flutter framework
- **cupertino_icons**: iOS-style icons

## License

This project is open source and available for personal and commercial use.

## Support

For issues or suggestions, feel free to customize the app according to your needs!

---

**Enjoy your daily dose of inspiration!** 🌟
