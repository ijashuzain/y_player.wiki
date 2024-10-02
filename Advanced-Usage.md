This guide covers more advanced features and usage patterns for YPlayer.

## Using YPlayerController

YPlayerController gives you programmatic control over the video player. Here's how to use it:

```dart
class AdvancedVideoPlayerPage extends StatefulWidget {
  @override
  _AdvancedVideoPlayerPageState createState() => _AdvancedVideoPlayerPageState();
}

class _AdvancedVideoPlayerPageState extends State<AdvancedVideoPlayerPage> {
  late YPlayer _yPlayer;
  late YPlayerController _controller;

  @override
  void initState() {
    super.initState();
    _yPlayer = YPlayer(
      youtubeUrl: 'https://www.youtube.com/watch?v=dQw4w9WgXcQ',
    );
    _controller = _yPlayer.getController();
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
                onPressed: _controller.play,
                child: Text('Play'),
              ),
              ElevatedButton(
                onPressed: _controller.pause,
                child: Text('Pause'),
              ),
              ElevatedButton(
                onPressed: _controller.stop,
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

## Next Steps

For more detailed information about the available properties and methods, check out the [API Reference](API-Reference) page. If you want to further customize the appearance of the player, see the [Customization](Customization) page.