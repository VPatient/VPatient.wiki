# VPatient Mobile Application

Welcome to the VPatient (Virtual Patient) mobile applications documentation. This document is intended for developers who want to develop the VPatient mobile application. VPatient mobile application currently uses Flutter, Firebase, Github Workflows.

# Setting up the development environment

## Flutter

Flutter is an open-source UI software development kit created by Google. It is used to develop applications for Android, iOS, Linux, Mac, Windows, Google Fuchsia, and the web from a single codebase. The first version of Flutter was known as codename "Sky" and ran on the Android operating system. It was unveiled at the 2015 Dart developer summit, with the stated intent of being able to render consistently at 120 frames per second.

### Installing Flutter

1. Download the following installation bundle to get the latest stable release of the Flutter SDK:
   - [Windows](https://storage.googleapis.com/flutter_infra/releases/stable/windows/flutter_windows_2.2.3-stable.zip)
   - [MacOS](https://storage.googleapis.com/flutter_infra/releases/stable/macos/flutter_macos_2.2.3-stable.zip)
   - [Linux](https://storage.googleapis.com/flutter_infra/releases/stable/linux/flutter_linux_2.2.3-stable.tar.xz)

2. Extract the zip file and place the contained flutter in the desired installation location for the Flutter SDK (for example, C:\src\flutter; do not install Flutter in a directory like C:\Program Files\ that requires elevated privileges).

3. Locate the file flutter_console.bat inside the flutter directory. Start it by double-clicking.

4. Run the following command to see if there are any dependencies you need to install to complete the setup (for verbose output, add the -v flag):

   ```bash
   flutter doctor
   ```

5. Install the Android SDK

   - Download and install [Android Studio](https://developer.android.com/studio)
   - Start Android Studio, and go through the ‘Android Studio Setup Wizard’. This installs the latest Android SDK, Android SDK Command-line Tools, and Android SDK Build-Tools, which are required by Flutter when developing for Android.

6. Set up your Android device

   - Enable Developer options and USB debugging on your device. Detailed instructions are available in the [Android documentation](https://developer.android.com/studio/debug/dev-options).
   - Windows-only: Install the [Google USB Driver](https://developer.android.com/studio/run/win-usb).
   - Using a USB cable, plug your phone into your computer. If prompted on your device, authorize your computer to access your device.
   - In the terminal, run the `flutter devices` command to verify that Flutter recognizes your connected Android device.

7. Set up the Android emulator

    - Enable [VM acceleration](https://developer.android.com/studio/run/emulator-acceleration) on your machine.
    - Launch Android Studio, click the AVD Manager icon, and select Create Virtual Device…
    - In older versions of Android Studio, you should instead launch Android Studio > Tools > Android > AVD Manager and select Create Virtual Device…. (The Android submenu is only present when inside an Android project.)
    - Choose a device definition and select Next.
    - Select one or more system images for the Android versions you want to emulate, and select Next. An x86 or x86_64 image is recommended.
    - Under Emulated Performance, select Hardware - GLES 2.0 to enable [hardware acceleration](https://developer.android.com/studio/run/emulator-acceleration#accel-graphics).
    - Verify the AVD configuration is correct, and select Finish.

8. Run the following command to see if there are any dependencies you need to install to complete the setup (for verbose output, add the -v flag):

    ```bash
    flutter doctor
    ```

### Configuring editor

#### Visual Studio Code

1. Install the [Flutter](https://marketplace.visualstudio.com/items?itemName=Dart-Code.flutter) and [Dart](https://marketplace.visualstudio.com/items?itemName=Dart-Code.dart-code) plugins.

2. Open the project folder in VS Code by selecting File > Open Folder... and selecting the `vpatient` folder.

3. Run the following command to see if there are any dependencies you need to install to complete the setup (for verbose output, add the -v flag):

    ```bash
    flutter doctor
    ```

#### Android Studio

1. Install the [Flutter](https://plugins.jetbrains.com/plugin/9212-flutter) plugin.

2. Open the project folder in Android Studio by selecting File > Open... and selecting the `vpatient` folder.

3. Run the following command to see if there are any dependencies you need to install to complete the setup (for verbose output, add the -v flag):

    ```bash
    flutter doctor
    ```

## Firebase

Firebase is a platform developed by Google for creating mobile and web applications. It was originally an independent company founded in 2011. In 2014, Google acquired the platform and it is now their flagship offering for app development.

### Installing Firebase App Distribution with Github Workflows

1. Create a Firebase project in the [Firebase console](https://console.firebase.google.com/).

2. Register your app with Firebase

   - In the center of the Firebase console's project overview page, click the Android icon (plat_android) to launch the setup workflow.
   - Enter your app's package name in the Android package name field.
   - Optionally, enter other app information such as app nickname and debug signing certificate SHA-1.
   - Click Register app.

3. Add a Firebase configuration file

    - Click Download google-services.json to obtain your Firebase Android config file (google-services.json).
    - Move your config file into the module (app-level) directory of your app.

4. Add the Firebase SDK

    - Add the classpath to the [project level](https://developer.android.com/studio/build#top-level) build.gradle file.
    - Add the apply plugin line at the bottom of the file to enable the Gradle plugin.
    - Add the dependency for the [Firebase SDK](https://firebase.google.com/docs/android/setup#available-libraries) to your app-level build.gradle file.

5. Generate firebase_options.dart

    - Run the following command to generate firebase_options.dart file.

    ```bash
    flutter pub run firebase_options_generator
    ```

6. Add firebase_options.dart to your project
    
        - Move your firebase_options.dart file into the lib directory of your app.

7. Add the Firebase SDK for App Distribution
    
        - Add the dependency for the [Firebase SDK](https://firebase.google.com/docs/app-distribution/android/distribute-gradle#add-sdk) to your app-level build.gradle file.

# Building the app

## Android

1. Connect a device or start the emulator

2. Run the following command to build the app and install it on your device:

    ```bash
    flutter run
    ```

## iOS

1. Connect a device or start the simulator

2. Run the following command to build the app and install it on your device:

    ```bash
    flutter run
    ```

# Project Structure

## lib

This directory contains all the source code for the VPatient mobile application.

## android

This directory contains all the source code for the Android application.

## ios

This directory contains all the source code for the iOS application.

## Abstractions

This directory contains all the source code for the abstractions used in the VPatient mobile application.

## Models

This directory contains all the source code for the models used in the VPatient mobile application.

## Screens

This directory contains all the source code for the screens used in the VPatient mobile application.

## Style

This directory contains all the source code for the styles used in the VPatient mobile application.

## Utils

This directory contains all the source code for the utils used in the VPatient mobile application.

## Widgets

This directory contains all the source code for the widgets used in the VPatient mobile application.

# Page Structure

VPatient mobile application uses GetX for state management. The following is the page structure of the VPatient mobile application.

## Create a new folder for the page

Create a new folder for the page in the `lib/screens` directory. The name of the folder should be the name of the page in lowercase.

## Create a new file for the page

Create a new file for the page in the folder created in the previous step. The name of the file should be the name of the page in lowercase. The name of the file should be end with the `view` keyword, for example `your_screen_name_view.dart`.The file should be a stateless widget.

## Create a new controller for the page

Create a new file for the page in the folder created in the previous step. The name of the file should be the name of the page in lowercase. The name of the file should be end with the `controller` keyword, for example `your_screen_name_controller.dart`.The file should be a GetX controller. If the page has a form, the controller should extend the `BaseForm` class. If the page does not have a form, the controller should extend the `GetxController` class. All the state variables should be defined in the controller.

## Inject controller to the View

Inject the controller to the view using the `Get.put()` method.

