Here are some minimal examples that you can use.

## Image styles
Some examples about the different image style.

### Banner

Here's a banner style with a 1.5 aspect ratio.

```swift
struct ScrollViewOnBoarding: OnBoarding {
  var image: ImageStyle? {
    .banner(Image("YOUR_IMAGE"), 1.5)
  }

  var title: Text {
    Text("Welcome")
  }

  var button: Text {
    Text("Continue")
  }
}
```

### Icon

Here's an icon style with a system image. You can of course use a custom image.

```swift
struct ScrollViewOnBoarding: OnBoarding {
  var image: ImageStyle? {
    .icon(Image(systemName: "app.fill"))
  }

  var title: Text {
    Text("Welcome")
  }

  var button: Text {
    Text("Continue")
  }
}
```

## Notice

### Without link

The notice will only be displayed with an icon and a description.

```swift
struct ScrollViewOnBoarding: OnBoarding {
  var image: ImageStyle? {
    .banner(Image("YOUR_IMAGE"), 1.5)
  }

  var title: Text {
    Text("Welcome")
  }

  var notice: Notice? {
    Notice(
      icon: Image(systemName: "desktopcomputer"),
      text: Text("This project is open-source, and you can contribute to it."),
    )
  }

  var button: Text {
    Text("Continue")
  }
}
```

### With link

The notice will be displayed with an icon, a description and a clickable link.

```swift
struct ScrollViewOnBoarding: OnBoarding {
  var image: ImageStyle? {
    .banner(Image("YOUR_IMAGE"), 1.5)
  }

  var title: Text {
    Text("Welcome")
  }

  var notice: Notice? {
    Notice(
      icon: Image(systemName: "desktopcomputer"),
      text: Text("This project is open-source, and you can contribute to it."),
      link: Link(
        title: Text("Learn more..."),
        url: URL(string: "https://github.com/mlbonniec/OnBoardingKit")
      )
    )
  }

  var button: Text {
    Text("Continue")
  }
}
```