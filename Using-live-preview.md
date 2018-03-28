## Using the Flutter Outline's live preview feature

The live preview feature is under active development, and is disabled by default.
You can enable it from the Flutter preferences page in IntelliJ or Android Studio.

## Making a widget previewable

In order to be previewable, the widget class must define a `forDesignTime()` constructor.
The reason for this is that widgets are usually created with context specific constructor
parameters. When rendering the preview of the widget, we don’t necessarily know the right
values for these parameters. So, we let the user to provide them for us via this specially
named constructor.

The code for a previewable widget may then look like this:

```dart
class MyWidget extends StatelessWidget {
  MyWidget();
  MyWidget.forDesignTime();

  @override
  Widget build(BuildContext context) {
    return new Column(
      crossAxisAlignment: CrossAxisAlignment.center,
      children: <Widget>[
        new Text('A'),
        new Text('BB'),
        new Text('CCC'),
      ],
    );
  }
}
```
