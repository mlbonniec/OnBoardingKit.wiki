You've 2 ways to display your on boarding view.

## View and Modifier

### `presentOnBoarding()` modifier

This modifier is an all-in-one OnBoardingView manager. This means that it'll handle the cache, to prevent displaying the view if it has already been presented to the user.


| Property | Type | Optional | Default value | Description |
| -------- | ---- | -------- | ------------- | ----------- |
| `onBoarding` | `OnBoarding` | No | `-` | Your on boarding struct. |
| `mode` | `OnBoardingPresentation.Mode` | Yes | `.fullscreen` | The presentation mode. It can be `.fullscreen` or `.sheet`. |
| `action` | `() -> Void` | Yes | `{}` | The callback action. |

```swift
Text("Hello, World")
  .presentOnBoarding(MyAwesomeOnBoarding(), mode: .sheet, action: {})
```

### `OnBoardingView` view

With this view, you've to manage yourself the system to show your view when needed (ex. on the first launch)  

| Property | Type | Optional | Default value | Description |
| -------- | ---- | -------- | ------------- | ----------- |
| `onBoarding` | `OnBoarding` | No | `-` | Your on boarding struct. |
| `animate` | `Bool` | Yes | `false` | Describe if the view should appear with an animation. |
| `action` | `() -> Void` | Yes | `{}` | The callback action. |

```swift
OnBoardingView(MyAwesomeOnBoarding(), animate: true, action: {})
```

> [!NOTE]
> Once reduce motion is enabled on device, `y` translation will not be played, only the opacity transition will occurs.

## Reset data store

When using the `presentOnBoarding` modifier, the value used to display (or not) the view is kept private. However, the static method `OnBoardingKit.resetDatastore()` can be used to reset the on boarding datastore to its initial state.