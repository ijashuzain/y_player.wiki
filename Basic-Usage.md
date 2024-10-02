This guide will show you how to implement YPlayer in your Flutter application for basic video playback.

## Creating a Simple Video Player

Here's a basic example of how to use YPlayer to play a YouTube video:

```dart
import 'package:flutter/material.dart';
import 'package:y_player/y_player.dart';

class SimpleVideoPlayer extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('YPlayer Example')),
      body: YPlayer(
        youtubeUrl: 'https://www.youtube.com/watch?v=dQw4w9WgXcQ',
      ),
    );
  }
}
```

This code will create a basic video player that plays the YouTube video specified by the URL.

## Key Parameters

- `youtubeUrl`: The URL of the YouTube video you want to play. This is the only required parameter.

## Adding Callbacks

You can add callbacks to monitor the player's state and progress:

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

## Customizing the Player

You can customize various aspects of the player:

```dart
YPlayer(
  youtubeUrl: 'https://www.youtube.com/watch?v=dQw4w9WgXcQ',
  aspectRatio: 16 / 9,
  autoPlay: false,
  allowFullScreen: true,
  allowMuting: true,
  placeholder: Center(child: CircularProgressIndicator()),
)
```

These parameters allow you to:
- Set a specific aspect ratio
- Control whether the video autoplays
- Enable or disable fullscreen mode
- Allow or disallow muting
- Set a custom placeholder widget

## Next Steps

This covers the basics of using YPlayer. For more advanced usage, including controlling playback programmatically and further customization options, check out the [Advanced Usage](Advanced-Usage) page.