# Face Detector

A Flutter application that uses Google ML Kit to perform real-time face detection and eye blink detection using the device's camera.

## 📱 Features

- **Real-time Face Detection**: Detects faces in real-time using the device camera
- **Eye Blink Detection**: Monitors and displays the status of both left and right eyes (open/closed)
- **Face Tracking**: Tracks detected faces with bounding boxes
- **Front Camera Support**: Uses the front-facing camera for selfie-style detection
- **Visual Feedback**: Custom overlay painting to highlight detected faces
- **Fast Performance**: Optimized for speed using ML Kit's fast detection mode

## 🚀 Technologies Used

- **Flutter**: Cross-platform mobile framework
- **Google ML Kit**: Machine learning SDK for face detection
- **Camera Plugin**: Access to device camera
- **Custom Painters**: For drawing face detection overlays

## 📋 Prerequisites

Before running this application, ensure you have the following installed:

- Flutter SDK (>=2.16.2 <3.0.0)
- Dart SDK
- Android Studio / Xcode (for Android/iOS development)
- A physical device or emulator with camera support

## 🛠️ Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd facedetector-master
   ```

2. **Install dependencies**
   ```bash
   flutter pub get
   ```

3. **Run the app**
   ```bash
   flutter run
   ```

## 📦 Dependencies

- `google_ml_kit: ^0.11.0` - ML Kit SDK for face detection capabilities
- `camera: ^0.10.5+5` - Camera plugin for accessing device cameras
- `nb_utils: ^6.0.5` - Utility functions for Flutter

## 🎮 How to Use

1. **Launch the app** on your device
2. **Tap "DETECT EYE BLINK"** button on the home screen
3. **Position your face** within the camera view
4. The app will automatically:
   - Detect your face and draw a bounding box around it
   - Monitor your eye status (open/closed) for both eyes
   - Display real-time status updates on the screen

## 📁 Project Structure

```
lib/
├── main.dart                          # Application entry point
├── constants/
│   ├── constants.dart                 # App constants
│   └── imports.dart                   # Centralized imports
├── painters/
│   ├── coordinates_translator.dart    # Coordinate transformation utilities
│   └── face_detector_painter.dart     # Custom painter for face overlays
└── screens/
    ├── camera_view.dart               # Camera view widget
    └── face_detector_view.dart        # Face detection logic and UI
```

## 🔧 Configuration

### Face Detector Options

The app is configured with the following ML Kit settings (in `face_detector_view.dart`):

```dart
FaceDetectorOptions(
  enableContours: false,        // Contour detection disabled
  enableClassification: true,   // Eye blink classification enabled
  enableLandmarks: false,       // Facial landmarks disabled
  enableTracking: true,         // Face tracking enabled
  minFaceSize: 0.1,            // Minimum face size (10% of image)
  performanceMode: FaceDetectorMode.fast, // Optimized for speed
)
```

### Customization

You can customize the face detection behavior by modifying the `FaceDetectorOptions` in [lib/screens/face_detector_view.dart](lib/screens/face_detector_view.dart):

- **Enable Contours**: Set `enableContours: true` to detect facial contours
- **Enable Landmarks**: Set `enableLandmarks: true` to detect specific facial landmarks
- **Adjust Min Face Size**: Modify `minFaceSize` to change minimum detectable face size
- **Performance Mode**: Switch between `FaceDetectorMode.fast` and `FaceDetectorMode.accurate`

## 🔐 Permissions

### Android
The app requires camera permissions, which are already configured in the `AndroidManifest.xml`:
```xml
<uses-permission android:name="android.permission.CAMERA"/>
```

### iOS
Camera usage description is configured in `Info.plist`:
```xml
<key>NSCameraUsageDescription</key>
<string>This app uses the camera for face detection</string>
```

## 🎯 Key Components

### 1. Face Detector View
- Initializes ML Kit Face Detector
- Processes camera frames in real-time
- Updates UI with detection results
- Monitors eye open/closed probability

### 2. Camera View
- Manages camera lifecycle
- Streams camera frames for processing
- Displays custom paint overlays
- Handles camera permissions

### 3. Face Detector Painter
- Draws bounding boxes around detected faces
- Renders detection overlays on camera preview
- Handles coordinate transformations

## 🐛 Troubleshooting

### Camera not working
- Ensure camera permissions are granted
- Test on a physical device (emulators may have limited camera support)
- Check that no other app is using the camera

### Face detection not accurate
- Ensure adequate lighting
- Position face within the camera frame
- Try adjusting the `performanceMode` to `accurate` mode

### Build errors
```bash
flutter clean
flutter pub get
flutter run
```

## 📱 Supported Platforms

- ✅ Android
- ✅ iOS

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License

This project is provided as-is for educational and development purposes.

## 🙏 Acknowledgments

- Google ML Kit team for the face detection SDK
- Flutter team for the amazing framework
- Camera plugin maintainers

## 📞 Support

If you encounter any issues or have questions, please open an issue in the repository.

---

**Note**: This app requires a device with a functional camera. It works best in well-lit environments with the user's face clearly visible to the camera.
