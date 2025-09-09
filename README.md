# Meals App

A beautiful Flutter application for browsing and managing meal recipes with filtering and favorites functionality.

## 🍽️ Features

- **Meal Categories**: Browse meals organized by categories (Italian, Quick & Easy, Hamburgers, German, Light & Lovely, Exotic, Breakfast, Asian, French, Summer)
- **Recipe Details**: View detailed meal information including ingredients, cooking steps, duration, and complexity
- **Favorites System**: Save and manage your favorite meals
- **Advanced Filtering**: Filter meals by dietary preferences:
  - Gluten-free
  - Lactose-free
  - Vegetarian
  - Vegan
- **Modern UI**: Dark theme with Material Design 3 and Google Fonts
- **State Management**: Built with Riverpod for efficient state management

## 🏗️ Architecture

### Project Structure
```
lib/
├── data/
│   └── dummy_data.dart          # Sample meal and category data
├── models/
│   ├── category.dart            # Category model
│   └── meal.dart               # Meal model with enums
├── providers/
│   ├── favorites_provider.dart  # Favorites state management
│   ├── filters_provider.dart    # Filter state management
│   └── meals_provider.dart      # Meals data provider
├── screens/
│   ├── categories.dart          # Categories overview screen
│   ├── filters.dart            # Filter settings screen
│   ├── meal_details.dart       # Individual meal details
│   ├── meals.dart              # Meals list screen
│   └── tabs.dart               # Main navigation screen
├── widgets/
│   ├── category_grid_item.dart # Category display widget
│   ├── main_drawer.dart        # Navigation drawer
│   ├── meal_item.dart          # Meal list item widget
│   └── meal_item_trait.dart    # Meal trait display widget
└── main.dart                   # App entry point
```

### Key Components

#### Models
- **Meal**: Comprehensive meal model with properties for ingredients, steps, dietary restrictions, complexity, and affordability
- **Category**: Simple category model with id, title, and color

#### State Management
- **Riverpod**: Used for reactive state management
- **Providers**: Separate providers for meals, favorites, and filters
- **Filtered Data**: Real-time filtering based on user preferences

#### UI Components
- **Bottom Navigation**: Switch between Categories and Favorites
- **Drawer Navigation**: Access to filters and other settings
- **Grid Layout**: Responsive category and meal displays
- **Detail Views**: Comprehensive meal information display

## 🚀 Getting Started

### Prerequisites
- Flutter SDK (>=3.2.5)
- Dart SDK
- Android Studio / VS Code
- Android/iOS development environment

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd meals
   ```

2. **Install dependencies**
   ```bash
   flutter pub get
   ```

3. **Run the app**
   ```bash
   flutter run
   ```

### Dependencies

The app uses the following key dependencies:
- `flutter_riverpod: 2.3.2` - State management
- `google_fonts: ^4.0.3` - Typography
- `transparent_image: ^2.0.1` - Image handling

## 📱 Usage

### Navigation
- **Bottom Tabs**: Switch between Categories and Favorites
- **Drawer Menu**: Access filters and settings
- **Tap Categories**: Browse meals by category
- **Tap Meals**: View detailed recipe information

### Features
1. **Browse Categories**: Select a meal category to see available recipes
2. **View Meal Details**: Tap on any meal to see ingredients, steps, and cooking information
3. **Add to Favorites**: Tap the star icon on any meal to add/remove from favorites
4. **Filter Meals**: Use the drawer menu to access filters and customize your meal search
5. **Manage Favorites**: View all your saved meals in the Favorites tab

### Meal Information
Each meal includes:
- **Basic Info**: Title, image, duration, complexity, affordability
- **Ingredients**: Complete list of required ingredients
- **Cooking Steps**: Step-by-step cooking instructions
- **Dietary Info**: Gluten-free, lactose-free, vegan, vegetarian indicators

## 🎨 Design

- **Theme**: Dark Material Design 3 theme
- **Color Scheme**: Orange-based color palette
- **Typography**: Google Fonts (Lato)
- **Icons**: Material Design icons
- **Layout**: Responsive grid and list layouts

## 🔧 Development

### Adding New Meals
To add new meals, edit `lib/data/dummy_data.dart` and add meal objects following the Meal model structure.

### Adding New Categories
Add new categories in the dummy data file and ensure they have unique IDs and appropriate colors.

### State Management
The app uses Riverpod for state management:
- `mealsProvider`: Provides meal data
- `favoriteMealsProvider`: Manages favorite meals
- `filtersProvider`: Handles meal filtering

## 📄 License

This project is for educational purposes and demonstrates Flutter app development concepts.

## 🤝 Contributing

Feel free to submit issues and enhancement requests!

---

Built with ❤️ using Flutter and Riverpod
