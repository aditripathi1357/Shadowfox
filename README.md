# 📱 Android Development Projects Collection

A comprehensive collection of **beginner-level Android applications** built with **Kotlin**, demonstrating fundamental concepts in mobile app development. This repository contains two complete projects showcasing authentication, UI design, navigation, and mathematical computation.

## 🎯 Projects Overview

| Project | Description | Skills Covered | Status |
|---------|-------------|----------------|--------|
| 🔐 **Simple Login App** | Authentication system with welcome page | EditText, Validation, Intents, SharedPreferences | ✅ Complete |
| 🧮 **Basic Calculator App** | Feature-rich calculator with memory & scientific functions | Layouts, Event Handling, Arithmetic Logic | ✅ Complete |

---

## 🔐 Project 1: Simple Login Page with Welcome Page

### Overview
A secure authentication application that demonstrates user login, input validation, navigation between activities, and data persistence using modern Android development practices.

### 📱 Features

#### Core Functionality
- **User Authentication** - Secure login with credential validation
- **Input Validation** - Real-time validation with error messages
- **Activity Navigation** - Smooth transitions using Intents
- **Material Design UI** - Clean, modern interface

#### Enhanced Features
- **🔒 Forgot Password Dialog** - Helper dialog with demo credentials
- **⚠️ Login Attempt Limiting** - Maximum 3 attempts with counter
- **💾 User Persistence** - Remembers last logged-in user using SharedPreferences
- **👤 User Profile Page** - Additional profile screen with user information
- **🕒 Login Timestamp** - Displays login time on welcome screen

### 🚀 Demo Credentials
```
Username: admin
Password: password123
```

### 📸 App Flow
```
[Login Screen]          [Welcome Screen]         [Profile Screen]
┌─────────────┐        ┌─────────────┐         ┌─────────────┐
│   🔐 Icon   │        │   👋 Icon   │         │   👤 Icon   │
│             │        │             │         │             │
│ Welcome     │   ✅   │ Welcome     │   👤    │ User Profile│
│ Back!       │ ────▶  │ back, admin!│ ──────▶ │             │
│             │ Login  │             │ Profile │ Username:   │
│ [Username ] │        │ Logged in:  │         │ admin       │
│ [Password ] │        │ Aug 30, 2025│         │             │
│             │        │             │         │ Email:      │
│ Forgot Pass?│        │ [VIEW PROF] │         │ admin@ex... │
│             │        │ [SETTINGS ] │         │             │
│ [ LOGIN   ] │        │             │         │ Member:     │
│             │        │ [ LOGOUT  ] │         │ Jan 2024    │
│ Demo: admin │        │             │         │             │
│ /password123│        │             │         │ [   BACK  ] │
└─────────────┘        └─────────────┘         └─────────────┘
```

### 🛠️ Technical Implementation
- **Activities**: MainActivity (Login), WelcomeActivity, ProfileActivity
- **Storage**: SharedPreferences for user persistence
- **Navigation**: Intent-based with data passing
- **Validation**: Real-time input validation with error states
- **Security**: Attempt limiting and session management

---

## 🧮 Project 2: Basic Calculator App

### Overview
A comprehensive calculator application featuring both basic arithmetic and advanced mathematical functions with a modern dark theme interface and memory operations.

### 📱 Features

#### Core Functionality
- **Basic Arithmetic** - Addition (+), Subtraction (-), Multiplication (×), Division (÷)
- **Clean UI Design** - Modern dark theme with Material Design
- **Button Interactions** - Responsive button feedback and animations
- **Real-time Display** - Instant calculation updates

#### Enhanced Features
- **🧠 Memory Functions** - M+ (Memory Add), M- (Memory Subtract), MR (Memory Recall), MC (Memory Clear)
- **🔬 Scientific Functions** - Square Root (√), Logarithm (log)
- **🗑️ Clear Operations** - C (Clear current), AC (All Clear), Backspace (⌫)
- **⚡ Advanced Input** - Decimal support, operator chaining, error prevention
- **🛡️ Error Handling** - Division by zero protection, invalid input handling

### 📸 Calculator Interface
```
[Calculator Layout]
┌─────────────────────────┐
│  Memory: M: 125.50      │  ← Memory indicator
│                         │
│            1,234.56     │  ← Main display (right-aligned)
└─────────────────────────┘
┌─────────────────────────┐
│ MC   MR   M+   M-       │  ← Memory functions
│ √    log  AC   ⌫        │  ← Scientific & clear functions
│ C    00   .    ÷        │  ← Clear & division
│ 7    8    9    ×        │  ← Numbers & multiplication
│ 4    5    6    -        │  ← Numbers & subtraction
│ 1    2    3    +        │  ← Numbers & addition
│     0          =        │  ← Zero (wide) & equals
└─────────────────────────┘
```

### 🧮 Operations Guide

#### Basic Operations
- **Numbers (0-9)**: Input digits
- **Decimal (.)**: Add decimal point
- **Operators (+, -, ×, ÷)**: Perform calculations
- **Equals (=)**: Execute calculation

#### Memory Functions
- **M+**: Add current number to memory
- **M-**: Subtract current number from memory
- **MR**: Recall number from memory
- **MC**: Clear memory

#### Scientific Functions
- **√**: Calculate square root
- **log**: Calculate base-10 logarithm

#### Clear Functions
- **C**: Clear current input
- **AC**: Clear all (reset calculator)
- **⌫**: Backspace (remove last digit)

---

## 🏗️ Project Architecture

### File Structure
```
android-projects-collection/
├── README.md                    # This file
├── login-app/                   # Login Project
│   ├── app/src/main/
│   │   ├── java/com/example/welcomepage/
│   │   │   ├── MainActivity.kt           # Login logic
│   │   │   ├── WelcomeActivity.kt        # Welcome screen
│   │   │   └── ProfileActivity.kt        # Profile screen
│   │   ├── res/
│   │   │   ├── layout/
│   │   │   │   ├── activity_main.xml     # Login UI
│   │   │   │   ├── activity_welcome.xml  # Welcome UI
│   │   │   │   └── activity_profile.xml  # Profile UI
│   │   │   ├── values/
│   │   │   │   ├── colors.xml           # App colors
│   │   │   │   └── styles.xml           # UI styles
│   │   │   └── drawable/                # Button backgrounds
│   │   └── AndroidManifest.xml          # App config
│   └── build.gradle
└── calculator-app/              # Calculator Project
    ├── app/src/main/
    │   ├── java/com/example/calculator/
    │   │   └── MainActivity.kt           # Calculator logic
    │   ├── res/
    │   │   ├── layout/
    │   │   │   └── activity_calculator.xml # Calculator UI
    │   │   ├── values/
    │   │   │   ├── colors.xml           # Dark theme colors
    │   │   │   └── styles.xml           # Button styles
    │   │   └── drawable/                # Button backgrounds
    │   └── AndroidManifest.xml          # App config
    └── build.gradle
```

## 🎯 Learning Objectives

### Fundamental Android Concepts
1. **Activity Lifecycle** - Understanding onCreate(), navigation, and state management
2. **UI Components** - EditText, Button, TextView, LinearLayout implementation
3. **Event Handling** - Click listeners and user interaction management
4. **Data Validation** - Input checking, error handling, and user feedback
5. **Navigation** - Intent-based navigation with data passing between activities
6. **Local Storage** - SharedPreferences for data persistence

### Advanced Topics
7. **Material Design** - Modern UI principles and component styling
8. **Error Handling** - Graceful error management and user feedback
9. **State Management** - Maintaining application state across activities
10. **Mathematical Processing** - Implementing complex calculations and scientific functions

## 🚀 Getting Started

### Prerequisites
- **Android Studio**: Arctic Fox or later
- **Android SDK**: API 21+ (Android 5.0+)
- **Kotlin**: Plugin enabled
- **Git**: For version control

### Installation
1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/android-projects-collection.git
   cd android-projects-collection
   ```

2. **Open Projects in Android Studio**

   **For Login App:**
   ```bash
   cd login-app
   # Open this folder in Android Studio
   ```

   **For Calculator App:**
   ```bash
   cd calculator-app  
   # Open this folder in Android Studio
   ```

3. **Sync and Run**
    - Wait for Gradle sync to complete
    - Connect device or start emulator
    - Click Run button or press `Shift + F10`

### Configuration
- **compileSdk**: 35
- **minSdk**: 21 (Android 5.0+)
- **targetSdk**: 35
- **Language**: Kotlin

## 🧪 Testing Guide

### Login App Testing
- ✅ **Valid Login**: Use demo credentials (admin/password123)
- ✅ **Invalid Login**: Test error handling with wrong credentials
- ✅ **Empty Fields**: Verify validation messages appear
- ✅ **Login Attempts**: Test 3-attempt limitation
- ✅ **Forgot Password**: Check dialog functionality
- ✅ **User Persistence**: Verify username remembering
- ✅ **Navigation Flow**: Test all screen transitions

### Calculator App Testing
- ✅ **Basic Math**: Test +, -, ×, ÷ operations
- ✅ **Decimal Numbers**: Test floating-point calculations
- ✅ **Memory Functions**: Test M+, M-, MR, MC operations
- ✅ **Scientific Functions**: Test √ and log operations
- ✅ **Error Handling**: Test division by zero protection
- ✅ **Clear Functions**: Test C, AC, and backspace
- ✅ **Edge Cases**: Test with large numbers and complex operations

## 🎨 Design System

### Color Schemes

**Login App (Light Theme)**
- Primary: Blue (#2196F3)
- Background: Light Gray (#F5F5F5)
- Text: Dark Gray (#212121)
- Accent: Pink (#FF4081)

**Calculator App (Dark Theme)**
- Background: Dark Charcoal (#1E1E1E)
- Display: Dark Gray (#2E2E2E)
- Numbers: Medium Gray (#3E3E3E)
- Operators: Orange (#FF9500)
- Functions: Light Gray (#A5A5A5)
- Memory: Blue (#4A90E2)

### UI Principles
- **Material Design 3** guidelines
- **Responsive layouts** for different screen sizes
- **Consistent spacing** and typography
- **Intuitive navigation** patterns
- **Accessibility** considerations

## 🔧 Customization Ideas

### Easy Modifications
- **Color Themes**: Change color schemes in `colors.xml`
- **Text Sizes**: Modify font sizes and weights
- **Button Styling**: Update button shapes and animations
- **Validation Rules**: Adjust password requirements and login attempts

### Advanced Enhancements

#### Login App Extensions
- **Database Integration**: Replace hardcoded credentials with SQLite
- **Biometric Authentication**: Add fingerprint/face recognition
- **Network Authentication**: Integrate with REST APIs
- **User Registration**: Add sign-up functionality
- **Password Recovery**: Implement email-based password reset
- **Multi-user Support**: Support multiple user accounts

#### Calculator App Extensions
- **Scientific Mode**: Add trigonometric functions (sin, cos, tan)
- **History Feature**: Store and display calculation history
- **Unit Converter**: Add measurement conversions
- **Graphing Calculator**: Plot mathematical functions
- **Programming Mode**: Binary, hexadecimal, octal calculations
- **Voice Input**: Speech-to-text number input
- **Themes**: Light/dark mode toggle

## 🐛 Troubleshooting

### Common Issues

#### Both Projects
1. **ClassNotFoundException**: Ensure package names match in all files
2. **Layout Issues**: Verify all drawable resources exist
3. **Build Errors**: Check Gradle sync and SDK versions
4. **Import Issues**: Verify correct import statements

#### Login App Specific
5. **SharedPreferences Issues**: Check context and file permissions
6. **Navigation Crashes**: Verify activity declarations in AndroidManifest
7. **Validation Not Working**: Check EditText references and validation logic

#### Calculator App Specific
8. **Button Not Responding**: Verify OnClickListener setup
9. **Calculation Errors**: Check arithmetic logic implementation
10. **Display Issues**: Verify TextView references and formatting

### Debug Tips
- Use `Log.d()` statements for debugging
- Check Logcat for detailed error messages
- Verify resource IDs match between XML and Kotlin
- Test on different device sizes and API levels

## 📚 Learning Resources

### Official Documentation
- [Android Developer Docs](https://developer.android.com/)
- [Kotlin Documentation](https://kotlinlang.org/docs/)
- [Material Design Guidelines](https://material.io/design)

### Specific Topics
- [Activities and Intents](https://developer.android.com/guide/components/activities)
- [SharedPreferences Guide](https://developer.android.com/training/data-storage/shared-preferences)
- [Input Validation](https://developer.android.com/training/keyboard-input/style)
- [Layout Design](https://developer.android.com/guide/topics/ui/declaring-layout)

### Advanced Learning
- [Android Architecture Patterns](https://developer.android.com/jetpack/guide)
- [Testing Android Apps](https://developer.android.com/training/testing)
- [Performance Optimization](https://developer.android.com/topic/performance)

## 🏆 Skills Demonstrated

### Technical Skills
- **Kotlin Programming**: Modern Android development language
- **Android SDK**: Framework components and APIs
- **Material Design**: UI/UX design principles
- **Git Version Control**: Code management and collaboration
- **Problem Solving**: Debugging and optimization techniques

### Software Engineering Practices
- **Clean Code**: Readable and maintainable code structure
- **Error Handling**: Robust exception management
- **User Experience**: Intuitive and responsive interfaces
- **Testing**: Comprehensive application testing
- **Documentation**: Clear project documentation

## 👨‍💻 About This Project

This collection represents a comprehensive introduction to Android development, built during the **ShadowFox Android Development Internship (August 2025)**. Each project demonstrates progression from basic concepts to more advanced functionality, providing a solid foundation for mobile app development.

### Internship Achievement Summary
- ✅ **2 Complete Android Applications** built from scratch
- ✅ **Modern Kotlin Development** with best practices
- ✅ **Material Design Implementation** with custom theming
- ✅ **Advanced Features** beyond basic requirements
- ✅ **Comprehensive Documentation** and testing

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🤝 Contributing

Contributions are welcome! Please feel free to submit pull requests for:
- Bug fixes and improvements
- Additional features and functionality
- Documentation updates
- UI/UX enhancements
- Performance optimizations

### How to Contribute
1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

⭐ **Star this repository if these projects helped you learn Android development!**

## 📞 Contact

Built with ❤️ during Android development learning journey. Feel free to reach out for questions or collaboration opportunities!

---

**Happy Coding! 🚀**