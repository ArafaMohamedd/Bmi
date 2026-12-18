# BMI Calculator

A Flutter app that takes a few personal details and explains the user's physical
condition. It shows the BMI value with the matching category, keeps a history of
previous results, and works in both English and Arabic with light and dark
themes.

## Screenshots

|  |  |  |
|:--:|:--:|:--:|
| <img src="screenshots/01-calculator-light.jpg" width="200" alt="Calculator, English light"><br>**Calculator, English light** | <img src="screenshots/02-calculator-dark.jpg" width="200" alt="Calculator, English dark"><br>**Calculator, English dark** | <img src="screenshots/03-result-normal.jpg" width="200" alt="Result: Normal, English dark"><br>**Result: Normal, English dark** |
| <img src="screenshots/04-result-overweight.jpg" width="200" alt="Result: Overweight, English dark"><br>**Result: Overweight, English dark** | <img src="screenshots/05-result-obese.jpg" width="200" alt="Result: Obese, English dark"><br>**Result: Obese, English dark** | <img src="screenshots/06-history.jpg" width="200" alt="History, English dark"><br>**History, English dark** |
| <img src="screenshots/07-calculator-arabic.jpg" width="200" alt="Calculator, Arabic light"><br>**Calculator, Arabic light** | <img src="screenshots/08-result-arabic.jpg" width="200" alt="Result, Arabic light"><br>**Result, Arabic light** | <img src="screenshots/09-history-arabic.jpg" width="200" alt="History, Arabic light"><br>**History, Arabic light** |

## Features

- Height, weight, age and gender inputs
- BMI result with a normal, overweight or obese reading
- History of earlier calculations
- English and Arabic, light and dark themes

## Tech stack

- Flutter and Dart

## Getting started

```bash
flutter pub get
flutter run
```

## Project structure

```
lib/
  main.dart    App entry and theme
  home.dart    Input screen
  result.dart  Result and history screens
```
