# Meal Catalog UI

Flutter food catalog interface with local sample items, prices and detail navigation.

**Türkçe:** Yerel örnek yemekleri görselleri ve fiyatlarıyla listeleyen Flutter arayüz çalışması.

## Technology

Flutter · Dart · Material widgets

## What it demonstrates

- Render a local list of meals, images and Turkish lira prices.
- Open a selected meal in a detail screen.
- Use a separate meal model and bundled image assets.

## Getting started

Use a Flutter SDK whose bundled Dart version satisfies `>=3.3.1 <4.0.0` (see `pubspec.yaml`). Select a Flutter device or emulator. 

```sh
flutter pub get
flutter run
```

Keep the asset folders in the repository; they are declared in `pubspec.yaml`.

## Code map

- [`lib/main.dart`](<lib/main.dart>): sample data and catalog list
- [`lib/Yemekler.dart`](<lib/Yemekler.dart>): meal model
- [`lib/DetaySayfasi.dart`](<lib/DetaySayfasi.dart>): meal details

## Current scope

The order button only prints a console message. This repository does not implement checkout, payment, delivery tracking or an order backend.
