YPlayer offers various customization options to tailor the video player to your app's needs. This guide covers the main ways you can customize the appearance and behavior of YPlayer.

## Aspect Ratio

You can set a custom aspect ratio for the video player:

```dart
YPlayer(
  youtubeUrl: 'https://www.youtube.com/watch?v=dQw4w9WgXcQ',
  aspectRatio: 16 / 9,
)
```

If not specified, YPlayer will use the video's natural aspect ratio.

## Autoplay

Control whether the video should start playing automatically:

```dart
YPlayer(
  youtubeUrl: 'https://www.youtube.com/watch?v=dQw4w9WgXcQ',
  autoPlay: false,
)
```

## Fullscreen and Muting Controls

You can enable or disable fullscreen mode and muting controls:

```dart
YPlayer(
  youtubeUrl: 'https://www.youtube.com/watch?v=dQw4w9WgXcQ',
  allowFullScreen: true,
  allowMuting: true,
)
```

## Custom Widgets

YPlayer allows you to provide custom widgets for various states:

### Placeholder

Displayed before the video is initialized:

```dart
YPlayer(
  youtubeUrl: 'https://www.youtube.com/watch?v=dQw4w9WgXcQ',
  placeholder: Center(child: Text('Video is loading...')),
)
```

### Loading Widget

Shown when the video is loading:

```dart
YPlayer(
  youtubeUrl: 'https://www.youtube.com/watch?v=dQw4w9WgXcQ',
  loadingWidget: Center(child: CircularProgressIndicator()),
)
```

### Error Widget

Displayed when there's an error loading the video:

```dart
YPlayer(
  youtubeUrl: 'https://www.youtube.com/watch?v=dQw4w9WgXcQ',
  errorWidget: Center(child: Text('An error occurred')),
)
```

## Progress Bar Colors

You can customize the colors of the progress bar for both Material (Android) and Cupertino (iOS) designs:

```dart
YPlayer(
  youtubeUrl: 'https://www.youtube.com/watch?v=dQw4w9WgXcQ',
  materialProgressColors: ChewieProgressColors(
    playedColor: Colors.red,
    handleColor: Colors.redAccent,
    bufferedColor: Colors.redAccent.withOpacity(0.5),
    backgroundColor: Colors.grey,
  ),
  cupertinoProgressColors: ChewieProgressColors(
    playedColor: Colors.red,
    handleColor: Colors.redAccent,
    bufferedColor: Colors.redAccent.withOpacity(0.5),
    backgroundColor: Colors.grey,
  ),
)
```

## Callbacks

You can add custom callbacks to monitor the player's state and progress:

```dart
YPlayer(
  youtubeUrl: 'https://www.youtube.com/watch?v=dQw4w9WgXcQ',
  onStateChanged: (status) {
    print('Player status: $status');
  },
  onProgressChanged: (position, duration) {
    print('Progress: ${position.inSeconds}/${duration.inSeconds}');
  },
)
```

These callbacks allow you to perform custom actions based on the player's state or progress.

## Advanced Customization

For more advanced customization, you can use the `YPlayerController` to build a completely custom UI around the video player. See the [Advanced Usage](Advanced-Usage) page for more details on working with `YPlayerController`.

Remember, while customization can enhance the user experience, it's important to maintain consistency with platform guidelines and user expectations for video playback interfaces.