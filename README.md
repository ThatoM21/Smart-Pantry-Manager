<div align="center">

# 🥕 Smart Pantry Manager

### Cook what you have. Spend less. Waste less. 🌱

A local-first Android app that helps students keep track of pantry ingredients and discover recipes they can make with what is already at home.

[![Platform](https://img.shields.io/badge/platform-Android-3DDC84?logo=android&logoColor=white)](https://developer.android.com/)
[![Language](https://img.shields.io/badge/language-Java-orange?logo=openjdk&logoColor=white)](https://www.oracle.com/java/)
[![Min SDK](https://img.shields.io/badge/min%20SDK-24-blue)](https://developer.android.com/about/versions/nougat)
[![Target SDK](https://img.shields.io/badge/target%20SDK-36-6f42c1)](https://developer.android.com/about/versions/15)

</div>

---

## ✨ Why Smart Pantry Manager?

When money and ingredients are limited, it is easy to forget what is already in the kitchen, buy duplicates, or give up and order takeout. Smart Pantry Manager turns the ingredients you have into practical meal ideas, helping users make informed choices and reduce avoidable food waste. 🛒➡️🍽️

## 🚀 Features

- 🔐 **Create an account and log in** with locally stored user profiles.
- 🧺 **Manage your pantry** with full create, read, update, and delete functionality.
- ⚖️ **Track quantities and units** using grams, kilograms, millilitres, litres, or pieces.
- 🍳 **Find recipes from your pantry** using a recipe-matching engine.
- ✅ **Ready to cook** — recipes for which all required ingredients are available.
- 🟠 **Almost there** — recipes missing one to three ingredients, ordered by closeness.
- 📖 **View recipe details** including ingredients, missing items, and step-by-step methods.
- ⚙️ **Personalise suggestions** by showing or hiding the “Almost There” section.
- 🌿 **Helpful empty states** guide users when a pantry or recipe list has no results.

## 🧠 How recipe matching works

The app compares each seeded recipe with the signed-in user’s pantry:

| Result | Meaning |
| --- | --- |
| ✅ **Ready to cook** | The pantry contains every ingredient required by the recipe. |
| 🟠 **Almost there** | The pantry has some of the required ingredients and is missing no more than three. |
| 🌱 **No match yet** | The recipe is not shown when all of its ingredients are missing. |

Ingredient names are normalised to handle simple variations such as `tomatoes` and `tomato`. Compatible quantities are also converted when comparing `g` with `kg` or `ml` with `l`, and duplicate pantry entries can be combined. 🔎

## 📱 Typical user journey

1. **Create an account** or log in.
2. **Add pantry items** with a name, quantity, and unit.
3. Tap **Find Recipes From My Pantry**.
4. Explore recipes under **Ready to cook** or **Almost there**.
5. Tap a recipe to read its ingredients and method.
6. Use **Settings** to control near-match suggestions or log out.

## 🛠️ Tech stack

- **Language:** Java ☕
- **Platform:** Native Android
- **UI:** Android XML layouts, AndroidX AppCompat, Material Components, and custom `ArrayAdapter` list views
- **Data:** Local SQLite database through `SQLiteOpenHelper`
- **Build:** Gradle with the Android Gradle Plugin
- **Android support:** `minSdk 24`, `targetSdk 36`

No remote backend or API key is required. Pantry data, recipes, and local account data are handled on the device. 🔒

## 🗂️ Project structure

```text
app/
├── src/main/java/com/thato/smartpantrymanager/
│   ├── DatabaseHelper.java       # SQLite schema, local users, pantry data, and seed recipes
│   ├── RecipeMatcher.java        # Ingredient and quantity matching logic
│   ├── LoginActivity.java        # Login and registration flow
│   ├── PantryActivity.java       # Add, edit, delete, and view pantry items
│   ├── SuggestionsActivity.java  # Ready and almost-there recipe lists
│   └── RecipeDetailActivity.java # Recipe ingredients and cooking method
└── src/main/res/
    ├── layout/                   # Screen and list-item layouts
    ├── drawable/                 # Login background and app artwork
    └── values/                   # App strings, themes, and styles
```

## ▶️ Getting started

### Prerequisites

- Android Studio with the Android SDK installed
- A connected Android device or emulator running **API 24 or newer**
- A Java-compatible Android Studio/Gradle environment

### Run the app

1. Clone the repository:

   ```bash
   git clone https://github.com/ThatoM21/Smart-Pantry-Manager.git
   cd Smart-Pantry-Manager
   ```

2. Open the project in **Android Studio**.
3. Allow Gradle to sync and install any requested SDK components.
4. Select an emulator or connected device.
5. Click **Run** ▶️.

### Build and test from the command line

On macOS/Linux:

```bash
bash ./gradlew assembleDebug
bash ./gradlew test
```

On Windows:

```bat
gradlew.bat assembleDebug
gradlew.bat test
```

For instrumented tests, start an emulator or connect a device and run:

```bash
bash ./gradlew connectedAndroidTest
```

## 🌟 Current recipe collection

The database seeds the app with **20 read-only recipes**, including:

- 🍳 Scrambled Eggs on Toast
- 🧀 Cheese Omelette and Cheese Toastie
- 🥞 Pancakes and Banana Pancakes
- 🍝 Tomato Pasta, Beef Mince and Pasta, and Tuna Pasta
- 🍚 Egg Fried Rice, Chicken and Rice, and Rice and Beans
- 🥔 Mashed Potato, Cheesy Potato Bake, and Fried Potatoes
- 🥣 Vegetable Soup and other budget-friendly meal ideas

## 💡 Ideas for future improvements

- 📅 Add expiry dates and reminders for ingredients.
- 📷 Support barcode scanning for faster pantry updates.
- ➕ Allow users to create and save their own recipes.
- 🛍️ Generate a shopping list from missing recipe ingredients.
- ☁️ Add optional backup and multi-device synchronisation.
- 🧂 Improve quantity and unit validation for more ingredient types.

---

<div align="center">

Made to make everyday cooking a little smarter. 🥗

</div>
