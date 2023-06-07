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

<p align="center">
    <img src="img/architecture.png" alt="Architecture of the Application"/>
    <p align="center" style="font-weight: bold">Figure 1. Architecture of the Application</p>
</p>

Architecture of the application can be seen in Figure 1. Virtual Patient is a Flutter application developed using the "GetX" package. Below, we explain the key components and structure of the application:

1. **Page Structure:** The application organizes each page within separate folders. Each page folder contains the view and controller of that specific page. This structure promotes modularity and maintainability of the code.
2. **View:** Each page has a Dart file named “page_name_view.dart” that defines the user interface (UI) of the page. The view file includes the components and constructs the user interface.
3. **Controller:** Each page also has a Dart file named “page_name_controller.dart” that represents the controller of the page. The controller manages the page's states and implements the business logic. It handles user interactions, performs data exchange, and other operations. In addition, the controller is responsible for making API calls to retrieve data from external sources. It utilizes appropriate networking libraries or methods to establish connections with APIs, send requests, and process responses. The retrieved data is then processed and made available to the view for display or further manipulation.
4. **Dependency Injection:** The application utilizes the GetX package to enable dependency injection. Controllers are injected into their respective views, allowing easy access. This promotes code organization, proper dependency management, and enhances testability.
5. **GetX Storage:** The application employs "GetX Storage" as a data storage solution. It allows storing data throughout the application. GetX Storage provides a simple key-value storage mechanism for storing and accessing data. For example, it can be used to store login information, preferences, or temporary data.

This architecture emphasizes modularity, ensuring well-organized and maintainable code. The use of GetX enables dependency injection, making it easier to inject controllers into views and access them. Controllers also handle API calls, enabling data retrieval from external sources and integration with backend services.

<p align="center">
    <img src="img/folder_structure.png" alt="File structure of the application">
    <p align="center" style="font-weight: bold">Figure 2. Folder structure of the application</p>
</p>

<p align="center">
    <img src="img/example_folder.png" alt="Architecture of an example page">
    <p align="center" style="font-weight: bold">Figure 3. Architecture of an example page</p>
</p>

## UI Layer: 

The UI layer is composed of the view files under the "screens" folder and the components under the "widget" folder. This layer focuses on presenting the user interface without incorporating any state or logic. Its primary responsibility is to define the visual representation of the application's screens and components.

1. **Screens:** Each screen in the application is represented by a separate view file located within the "screens" folder. These view files define the layout and structure of the screen's user interface. They typically consist of various widgets and components arranged in a hierarchical structure to create the desired UI. Screens are responsible for displaying data, capturing user input, and triggering appropriate actions based on user interactions. All the screens inherited from the “StatelessWidget” class.
2. **Components:** The UI layer also includes reusable components located under the "widget" folder. These components are designed to be independent and reusable across different screens. They encapsulate specific UI elements or functionality that are commonly used throughout the application. Examples of components can include buttons, text fields, cards, or any other UI element that can be reused in multiple screens. By organizing components separately, the codebase becomes more modular and maintainable.
3. **Styling:** The UI layer follows a styling convention where styles are maintained in a dedicated "style" folder. This approach ensures consistent visual representation throughout the application. By centralizing styles, it becomes easier to manage and update the UI's appearance. Styles can include attributes like colors, fonts, spacing, or any other visual properties. This allows for easier maintenance and customization of the UI across the entire application.
4. **Navigation:** The navigation within the UI layer is implemented using the Get package. Get provides a simple and intuitive way to manage screen transitions and navigation. The navigation logic is typically defined within the view files using Get's navigation methods and widgets. These methods and widgets allow developers to navigate between screens, pass data, and handle routing within the application. 
Overall, the UI layer in this architecture separates the presentation concerns from the state and logic, focusing solely on defining the user interface. It organizes screens and components under specific folders, promotes code reusability, and centralizes styling.

Overall, the UI layer in this architecture separates the presentation concerns from the state and logic, focusing solely on defining the user interface. It organizes screens and components under specific folders, promotes code reusability, and centralizes styling.

````dart
// Example of a view file
class LoginScreen extends StatelessWidget {
  LoginScreen({Key? key}) : super(key: key);

  final _controller = Get.put(LoginController());

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: SingleChildScrollView(
        child: Container(
          alignment: Alignment.center,
          height: MediaQuery.of(context).size.height,
          decoration: const BoxDecoration(
              gradient: LinearGradient(
                  begin: Alignment.topLeft,
                  end: Alignment.bottomRight,
                  colors: [VPColors.gradientBegin, VPColors.gradientEnd])),
          child: Column(
            mainAxisAlignment: MainAxisAlignment.spaceEvenly,
            children: [
              FractionallySizedBox(
                widthFactor: 0.4,
                child: Image.asset(
                  "assets/images/icons/vpatient-logo.png",
                ),
              ),
              Column(
                children: [
                  VPTextField(
                      controller: _controller.emailController,
                      icon: Icons.mail,
                      text: "E-mail",
                      keyboardType: TextInputType.emailAddress),
                  VPTextField(
                    controller: _controller.passwordController,
                    icon: Icons.lock,
                    isObscured: true,
                    text: "Şifre",
                    keyboardType: TextInputType.text,
                  ),
                  VPButton(
                      width: 1.0,
                      bgColor: VPColors.primaryColor,
                      textColor: Colors.white,
                      text: "Giriş Yap",
                      function: () => _controller.signIn()),
                  InkWell(
                    onTap: () => _controller.navigateToRegister(),
                    child: Padding(
                      padding: const EdgeInsets.all(16.0),
                      child: Text(
                        "Hesabınız yok mu? Kayıt olmak için tıklayın.",
                        textAlign: TextAlign.center,
                        style: Theme.of(context).textTheme.caption,
                      ),
                    ),
                  ),
                ],
              ),
            ],
          ),
        ),
      ),
    );
  }
}
````

## State Management Layer:

State Management is responsible for managing the business logic of the pages in the application. This layer ensures that the state of each page is properly managed and that the corresponding UI components are updated accordingly. The following components are involved in the State Management layer:

1. **Controller Files:** Controller files are created for each page and are derived from the GetxController class provided by the GetX package. These controller files act as the bridge between the view and the business logic. They handle the state of the page and implement the necessary functionality to manipulate that state. The controller files are responsible for managing the data and actions specific to the page they belong to.
2. **Dependency Injection:** The controller files are injected into the corresponding view files to establish a connection between the UI and the business logic. This injection allows the view files to access and utilize the functionalities provided by the controller files. The injection process is typically done using the GetX package's dependency injection mechanism.

````dart 
// Example Dependency Injection (DI)
final _controller = Get.put(LoginController());
````

3. **State Management:** The controller files maintain the state of the pages. They store and update the necessary data required by the UI components. By updating the state in the controller, the associated UI components are automatically updated to reflect the changes. This enables a reactive UI, where any modifications to the state trigger immediate updates to the relevant UI elements.

````dart
// Example of a state variable
final _activePage = 0.obs;

// Setter
set setActivePage(int page) {
  _activePage.value = page;
}

// Getter
get activePage => _activePage;
````

````dart
// Example of a Observer widget for consume states in UI
Obx _indicators(dataLength) {
    return Obx(() => Row(
          mainAxisAlignment: MainAxisAlignment.center,
          children: List<Widget>.generate(dataLength, (index) {
            return Container(
              margin: const EdgeInsets.all(3),
              width: 10,
              height: 10,
              decoration: BoxDecoration(
                  color: _controller.activePage.value == index
                      ? VPColors.primaryColor
                      : Colors.black12,
                  shape: BoxShape.circle),
            );
          }),
        ));
````

4. **API Calls:** The controller files also handle API calls using the http package or any other suitable networking library. When an API call is made, the controller files send requests to the server and receive responses. The responses are typically in a raw format and need to be parsed into a structured model. The parsed data is then used to update the state of the page.

````dart
// Example of a API call
signIn() async {
    var email = emailController.text.trim();
    var password = passwordController.text.trim();

    if (!_validate(email, password)) return;

    final response = await http.post(Uri.parse(APIEndpoints.loginEndpoint),
        headers: {"Content-Type": "application/json"},
        body: json.encode({
          "email": email,
          "password": password,
        }));

    if (response.statusCode == 200) {
      await GetStorage().write("token", response.body);

      VPSnackbar.success("Giriş başarılı.");

      Get.off(() => HomeScreen());
    } else {
      VPSnackbar.error(response.body);
    }
  }
````

5. **Data Binding:** Once the data is retrieved and processed, the controller files bind the relevant data to the UI components. This data binding ensures that the UI components display the updated information retrieved from the API or any other data source. By binding the data to the UI, the components reflect the current state of the application.


# Creating New Page

VPatient mobile application uses GetX for state management. The following is the page structure of the VPatient mobile application.

## Create a new folder for the page

Create a new folder for the page in the `lib/screens` directory. The name of the folder should be the name of the page in lowercase.

## Create a new file for the page

Create a new file for the page in the folder created in the previous step. The name of the file should be the name of the page in lowercase. The name of the file should be end with the `view` keyword, for example `your_screen_name_view.dart`.The file should be a stateless widget.

## Create a new controller for the page

Create a new file for the page in the folder created in the previous step. The name of the file should be the name of the page in lowercase. The name of the file should be end with the `controller` keyword, for example `your_screen_name_controller.dart`.The file should be a GetX controller. If the page has a form, the controller should extend the `BaseForm` class. If the page does not have a form, the controller should extend the `GetxController` class. All the state variables should be defined in the controller.

## Inject controller to the View

Inject the controller to the view using the `Get.put()` method.

