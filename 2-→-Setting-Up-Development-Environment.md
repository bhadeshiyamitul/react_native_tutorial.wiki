# 2 → Setting Up Development Environment

## Overview
Setting up the development environment for React Native is an essential step before starting a project. This guide provides step-by-step instructions to configure your system for React Native app development.

## Steps to Set Up Development Environment

1. **Install Node.js and npm**
   - Download and install [Node.js](https://nodejs.org/) which includes npm (Node Package Manager).

2. **Install React Native CLI**
   - Install the React Native Command Line Interface (CLI) globally using npm:
     ```bash
     npm install -g react-native-cli
     ```

3. **Set Up Emulators or Physical Devices**
   - Choose an emulator or set up a physical device for testing your React Native apps.
   - For iOS: Install Xcode for iOS simulator.
   - For Android: Install Android Studio and set up Android Virtual Device (AVD) manager.

4. **Initialize a New React Native Project**
   - Create a new React Native project using the following command:
     ```bash
     npx react-native init YourProjectName
     ```

5. **Run Your React Native App**
   - Navigate to your project directory and run the app:
     ```bash
     cd YourProjectName
     npx react-native run-android   # For Android
     npx react-native run-ios       # For iOS
     ```

## Additional Resources
- [React Native Official Documentation - Getting Started](https://reactnative.dev/docs/getting-started)
- [Node.js Official Website](https://nodejs.org/)
- [React Native CLI Documentation](https://github.com/react-native-community/cli)
- [Android Studio](https://developer.android.com/studio)
- [Xcode](https://developer.apple.com/xcode/)

## Conclusion
A properly configured development environment is crucial for React Native app development. Following these steps ensures a smooth setup and helps you get started with building React Native applications.
