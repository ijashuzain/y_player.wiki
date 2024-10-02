This page provides a comprehensive overview of the YPlayer API, including all available classes, constructors, properties, and methods.

## YPlayer

The main class for creating a YouTube video player widget.

### Constructor

```dart
YPlayer({
  Key? key,
  required String youtubeUrl,
  double? aspectRatio,
  bool autoPlay = true,
  bool allowFullScreen = true,
  bool allowMuting = true,
  Widget? placeholder,
  Widget? loadingWidget,
  Widget? errorWidget,
  YPlayerStateCallback? onStateChanged,
  YPlayerProgressCallback? onProgressChanged,
  ChewieProgressColors? materialProgressColors,
  ChewieProgressColors? cupertinoProgressColors,
})
```

### Properties

- `youtubeUrl` (String, required): The URL of the YouTube video to play.
- `aspectRatio` (double, optional): The aspect ratio of the video player. If null, it uses the video's natural aspect ratio.
- `autoPlay` (bool, default: true): Whether to autoplay the video when it's ready.
- `allowFullScreen` (bool, default: true): Whether to allow fullscreen mode.
- `allowMuting` (bool, default: true): Whether to allow muting the video.
- `placeholder` (Widget, optional): The placeholder widget to display before the video is initialized.
- `loadingWidget` (Widget, optional): The widget to display when the video is loading.
- `errorWidget` (Widget, optional): The widget to display when there's an error loading the video.
- `onStateChanged` (YPlayerStateCallback, optional): Callback function triggered when the player's status changes.
- `onProgressChanged` (YPlayerProgressCallback, optional): Callback function triggered when the player's progress changes.
- `materialProgressColors` (ChewieProgressColors, optional): The colors to use for the progress bar on Android.
- `cupertinoProgressColors` (ChewieProgressColors, optional): The colors to use for the progress bar on iOS.

### Methods

- `getController()`: Returns the `YPlayerController` associated with this YPlayer instance.

## YPlayerController

Provides programmatic control over the video player.

### Properties

- `status` (YPlayerStatus): Gets the current status of the player.
- `position` (Duration): Gets the current playback position.
- `duration` (Duration): Gets the total duration of the video.

### Methods

- `play()`: Starts or resumes video playback.
- `pause()`: Pauses video playback.
- `stop()`: Stops video playback and resets to the beginning.

## YPlayerStatus

An enum representing the possible states of the video player.

```dart
enum YPlayerStatus {
  initialized,
  playing,
  paused,
  buffering,
  ended,
  error,
}
```

## Callback Types

- `YPlayerStateCallback`: `typedef void YPlayerStateCallback(YPlayerStatus status)`
- `YPlayerProgressCallback`: `typedef void YPlayerProgressCallback(Duration position, Duration duration)`

## ChewieProgressColors

A class to define custom colors for the video progress bar.

### Constructor

```dart
ChewieProgressColors({
  Color playedColor = const Color.fromRGBO(255, 0, 0, 0.7),
  Color bufferedColor = const Color.fromRGBO(30, 30, 200, 0.2),
  Color handleColor = const Color.fromRGBO(200, 200, 200, 1.0),
  Color backgroundColor = const Color.fromRGBO(200, 200, 200, 0.5),
})
```

### Properties

- `playedColor`: The color of the portion of the progress bar representing played content.
- `bufferedColor`: The color of the portion of the progress bar representing buffered content.
- `handleColor`: The color of the draggable handle on the progress bar.
- `backgroundColor`: The background color of the progress bar.