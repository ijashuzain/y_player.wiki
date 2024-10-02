# Welcome to the YPlayer Wiki

YPlayer is a Flutter package that provides an easy-to-use YouTube video player widget. It leverages the power of the `youtube_explode_dart` package for fetching video information and the `chewie` package for a customizable video player interface.

![YPlayer Logo](https://raw.githubusercontent.com/ijashuzain/y_player/main/misc/banner.png)

## Overview

YPlayer allows you to easily integrate YouTube videos into your Flutter applications with a rich set of features and customization options.

### Key Features

- Play YouTube videos directly in your Flutter app
- Responsive layout that adapts to different screen sizes
- Support for fullscreen mode
- Customizable aspect ratio
- Optional autoplay
- Muting control
- Customizable loading and error widgets
- Easy to use API with play, pause, and stop functionality
- Callback support for player state changes and progress updates
- Customizable progress bar colors for Android and iOS

## Getting Started

To start using YPlayer in your Flutter project, follow these steps:

1. Add YPlayer to your `pubspec.yaml` file:

   ```yaml
   dependencies:
     y_player: ^1.0.2+1
   ```

2. Run `flutter pub get` to install the package.

3. Import YPlayer in your Dart code:

   ```dart
   import 'package:y_player/y_player.dart';
   ```

4. Use the YPlayer widget in your app:

   ```dart
   YPlayer(
     youtubeUrl: 'https://www.youtube.com/watch?v=dQw4w9WgXcQ',
     onStateChanged: (status) {
       print('Player Status: $status');
     },
     onProgressChanged: (position, duration) {
       print('Progress: ${position.inSeconds}/${duration.inSeconds}');
     },
   )
   ```

## Documentation

For more detailed information about using YPlayer, check out the following wiki pages:

- [Installation](Installation)
- [Basic Usage](Basic-Usage)
- [Advanced Usage](Advanced-Usage)
- [API Reference](API-Reference)
- [Customization](Customization)
- [Troubleshooting](Troubleshooting)

## Contributing

We welcome contributions to YPlayer! If you'd like to contribute, please follow these steps:

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

Please make sure to update tests as appropriate and adhere to the existing coding style.

## Support

If you encounter any issues or have questions about using YPlayer, please [open an issue](https://github.com/yourusername/y_player/issues) on our GitHub repository.

## License

YPlayer is released under the MIT License. See the [LICENSE](https://github.com/yourusername/y_player/blob/main/LICENSE) file for more details.

---

Thank you for using YPlayer! We hope it helps you create amazing video experiences in your Flutter apps.
