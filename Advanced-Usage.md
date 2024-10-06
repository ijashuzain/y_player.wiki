# Advanced Controls for YPlayer

This guide covers more advanced features and usage patterns for YPlayer, including the new controller-based functionality introduced in version 1.1.0.

## Using YPlayerController

YPlayerController gives you programmatic control over the video player. Here's how to use it with the new controller-based functionality:

```dart
class AdvancedVideoPlayerPage extends StatefulWidget {
  @override
  _AdvancedVideoPlayerPageState createState() => _AdvancedVideoPlayerPageState();
}

class _AdvancedVideoPlayerPageState extends State<AdvancedVideoPlayerPage> {
  late YPlayer _yPlayer;
  YPlayerController? _controller;

  @override
  void initState() {
    super.initState();
    _yPlayer = YPlayer(
      youtubeUrl: 'https://www.youtube.com/watch?v=dQw4w9WgXcQ',
      onControllerReady: (controller) {
        setState(() {
          _controller = controller;
        });
      },
    );
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('Advanced YPlayer Example')),
      body: Column(
        children: [
          Expanded(child: _yPlayer),
          Row(
            mainAxisAlignment: MainAxisAlignment.spaceEvenly,
            children: [
              ElevatedButton(
                onPressed: () => _controller?.play(),
                child: Text('Play'),
              ),
              ElevatedButton(
                onPressed: () => _controller?.pause(),
                child: Text('Pause'),
              ),
              ElevatedButton(
                onPressed: () => _controller?.stop(),
                child: Text('Stop'),
              ),
            ],
          ),
        ],
      ),
    );
  }
}
```

## Migrating from Previous Versions

If you're updating from a version prior to 1.1.0, you'll need to make the following changes:

1. Remove any calls to `getController()` on the `YPlayer` instance.
2. Instead, use the `onControllerReady` callback in the `YPlayer` constructor to get the controller.
3. Make sure to null-check the controller before using it, as it might not be immediately available.

Here's a migration example:

```dart
// Old way
late YPlayer _yPlayer;
late YPlayerController _controller;

@override
void initState() {
  super.initState();
  _yPlayer = YPlayer(youtubeUrl: 'https://www.youtube.com/watch?v=dQw4w9WgXcQ');
  _controller = _yPlayer.getController();
}

// New way
late YPlayer _yPlayer;
YPlayerController? _controller;

@override
void initState() {
  super.initState();
  _yPlayer = YPlayer(
    youtubeUrl: 'https://www.youtube.com/watch?v=dQw4w9WgXcQ',
    onControllerReady: (controller) {
      setState(() {
        _controller = controller;
      });
    },
  );
}
```

## Custom Progress Colors

You can customize the colors of the progress bar for both Android (Material) and iOS (Cupertino):

```dart
YPlayer(
  youtubeUrl: 'https://www.youtube.com/watch?v=dQw4w9WgXcQ',
  materialProgressColors: ChewieProgressColors(
    playedColor: Colors.red,
    handleColor: Colors.redAccent,
    backgroundColor: Colors.grey,
    bufferedColor: Colors.red.withOpacity(0.2),
  ),
  cupertinoProgressColors: ChewieProgressColors(
    playedColor: Colors.red,
    handleColor: Colors.redAccent,
    backgroundColor: Colors.grey,
    bufferedColor: Colors.red.withOpacity(0.2),
  ),
  onControllerReady: (controller) {
    // Handle controller here
  },
)
```

## Error Handling

You can provide a custom widget to display when there's an error loading the video:

```dart
YPlayer(
  youtubeUrl: 'https://www.youtube.com/watch?v=dQw4w9WgXcQ',
  errorWidget: Center(
    child: Text('An error occurred while loading the video'),
  ),
  onControllerReady: (controller) {
    // Handle controller here
  },
)
```

## Responsive Layout

YPlayer is designed to be responsive, but you can further customize its behavior in different layouts:

```dart
LayoutBuilder(
  builder: (context, constraints) {
    if (constraints.maxWidth < 600) {
      // Mobile layout
      return YPlayer(
        youtubeUrl: 'https://www.youtube.com/watch?v=dQw4w9WgXcQ',
        aspectRatio: 16 / 9,
        onControllerReady: (controller) {
          // Handle controller here
        },
      );
    } else {
      // Tablet/Desktop layout
      return Row(
        children: [
          Expanded(
            flex: 2,
            child: YPlayer(
              youtubeUrl: 'https://www.youtube.com/watch?v=dQw4w9WgXcQ',
              aspectRatio: 16 / 9,
              onControllerReady: (controller) {
                // Handle controller here
              },
            ),
          ),
          Expanded(
            flex: 1,
            child: VideoDetails(),
          ),
        ],
      );
    }
  },
)
```

This example shows how you can adjust the layout based on the available width, providing a different experience on mobile versus tablet/desktop screens.

## Handling App Lifecycle and Fullscreen

The new controller-based functionality in version 1.1.0 improves handling of app lifecycle changes and fullscreen mode. The player will attempt to reinitialize itself when needed, such as when the app comes back from the background or exits fullscreen mode. This is handled automatically, but you can listen to state changes if needed:

```dart
YPlayer(
  youtubeUrl: 'https://www.youtube.com/watch?v=dQw4w9WgXcQ',
  onStateChanged: (status) {
    print('Player Status: $status');
  },
  onControllerReady: (controller) {
    // Handle controller here
  },
)
```

## Next Steps

For more detailed information about the available properties and methods, check out the [API Reference](API-Reference) page. If you want to further customize the appearance of the player, see the [Customization](Customization) page.