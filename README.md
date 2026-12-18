# BMI Calculator

A Flutter app that turns a few personal details into a plain answer about body weight. You pick a gender, drag the height slider, step the weight and age up or down, and press Calculate: the app shows the BMI value with the category it falls in. It is made for quick, repeatable checks rather than logging, and it works in English and Arabic with a light and a dark theme.

## What it does

- Gender, height, weight and age inputs, with a slider for height and steppers for the rest
- The BMI value with a reading of Thin, Normal, Overweight or Obese
- A history screen that keeps earlier results and plots them on a progress chart
- English and Arabic, with the Arabic layout flipped to right to left
- Light and dark themes, switched from the app bar

## Built with

- Flutter and Dart, no third-party packages
- Plain `StatefulWidget` and `setState` for the input state
- Three files in `lib`: `main.dart` for the app and theme, `home.dart` for the input screen, `result.dart` for the result

## My role

A practice project I built while learning Flutter, and the first app where I put real effort into theming. I built the input screen, the BMI calculation and the result screen, and added the Arabic and dark-theme variants afterwards.

## Inside the app

The same screens in both themes and both languages, plus the history the app keeps of earlier results.

|  |  |  |
|:--:|:--:|:--:|
| <img src="screenshots/01-calculator-light.jpg" width="200" alt="Calculator, English light"><br>**Calculator, English light** | <img src="screenshots/02-calculator-dark.jpg" width="200" alt="Calculator, English dark"><br>**Calculator, English dark** | <img src="screenshots/03-result-normal.jpg" width="200" alt="Result: Normal"><br>**Result: Normal** |
| <img src="screenshots/04-result-overweight.jpg" width="200" alt="Result: Overweight"><br>**Result: Overweight** | <img src="screenshots/05-result-obese.jpg" width="200" alt="Result: Obese"><br>**Result: Obese** | <img src="screenshots/06-history.jpg" width="200" alt="History and progress"><br>**History and progress** |
| <img src="screenshots/07-calculator-arabic.jpg" width="200" alt="Calculator, Arabic"><br>**Calculator, Arabic** | <img src="screenshots/08-result-arabic.jpg" width="200" alt="Result, Arabic"><br>**Result, Arabic** | <img src="screenshots/09-history-arabic.jpg" width="200" alt="History, Arabic"><br>**History, Arabic** |

## Running it

```bash
flutter pub get
flutter run
```
