## `OnBoarding` protocol

This protocol refers to the main configuration of the OnBoarding view. It contains all the elements that'll be displayed on the view.  
To create an on boarding view, you've to create a struct that conforms to the `OnBoarding` protocol.

| Property | Type | Optional | Default value | Description |
| -------- | ---- | -------- | ------------- | ----------- |
| `image` | [`ImageStyle`](#imagestyle-enum) | Yes | `nil` | The top image, usually the application icon, or a banner. |
| `title` | `Text` | No | - | The main title of the view. |
| `description` | `Text` | Yes | `nil` | A small text describing the your application. |
| `features` | [`[Feature]`](#feature-struct) | Yes | `[]` | A list of features available in your application. |
| `notice` | [`Notice`](#notice-struct) | Yes | `nil` | The bottom text notice. |
| `button` | `Text` | No | - | The text inside the bottom button. |

##  `ImageStyle` enum

This enum refers to the style of the image. Values contains one or two parameters, for the image and a potential aspect ratio.

| Property | Image | Aspect Ratio | Default Aspect Ratio | Description |
| -------- | ----- | ------------ | -------------------- | ----------- |
| icon | Yes | No | - | An image with an icon format. |
| banner | Yes | Yes | 1.1 | A full width image with an optional aspect ratio. |

## `Feature` struct

*Todo*

## `Notice` struct

*Todo*