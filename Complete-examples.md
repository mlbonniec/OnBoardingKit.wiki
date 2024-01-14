Here's some complete example.  
[TV+](#tv), [Freeform](#freeform) and [Journal](#journal) are Apple original views recreated with this library.

## TV+

> [!NOTE]
> This view is using a `banner` image style without an aspect ratio to preserve the image size, and a description

![Cover TV+](https://github.com/mlbonniec/OnBoardingKit/assets/29955402/498499b2-7a1a-4a78-b9a3-8ab2871ec417)

`TvPlusOnBoarding.swift`
```swift
struct TvPlusOnBoarding: OnBoarding {
  var image: ImageStyle? {
    .banner(Image(.Banners.tvplus), nil)
  }

  var title: Text {
    Text("1 year of Apple TV+")
  }

  var description: Text? {
    Text("Watch Apple Originals from the world's most creative minds in TV and film. Watch on or offline, share with your family.")
  }

  var notice: Notice? {
    Notice(text: Text("12 months free, then $4.99/month"))
  }

  var button: Text {
    Text("Enjoy 1 Year Free")
  }
}
```

`ContentView.swift`
```swift
import SwiftUI
import OnBoardingKit

struct ContentView: View {
  @State private var isShown: Bool = true
  private let onBoarding: OnBoarding = TvPlusOnBoarding()

  var body: some View {
    Text("Hello, World")
      .sheet(isPresented: $isShown) {
        OnBoardingView(TvPlusOnBoarding()) {
          isShown = false
        }
      }
  }
}
```

## Freeform

> [!NOTE]
> This view is using an `icon` image style and a feature list.

![Cover Freeform](https://github.com/mlbonniec/OnBoardingKit/assets/29955402/79f817c0-2482-44e1-b3a3-1bf773fd7bed)

`FreeformOnBoarding.swift`
```swift
import OnBoardingKit
import SwiftUI

struct FreeformOnBoarding: OnBoarding {
  var image: ImageStyle? {
    .icon(Image(.Icons.freeform))
  }

  var title: Text {
    Text("Welcome to Freeform")
  }

  var features: [Feature] {
    [
      Feature(
        image: Image(systemName: "brain.head.profile"),
        label: Text("Get Creative"),
        description: Text("Sketch out a project, design a mood board, brainstorm ideas and so much more.")
      ),
      Feature(
        image: Image(systemName: "doc.on.clipboard"),
        label: Text("Build Your Board"),
        description: Text("Add media, files, links, text and more anywhere on a board to design your creative space.")
      ),
      Feature(
        image: Image(systemName: "person.2.circle"),
        label: Text("Collaborate With Others"),
        description: Text("Invite people to your board and develop your best ideas together in real time.")
      )
    ]
  }

  var button: Text {
    Text("Continue")
  }
}
```

`ContentView.swift`
```swift
import SwiftUI
import OnBoardingKit

struct ContentView: View {
  private let onBoarding: OnBoarding = FreeformOnBoarding()

  var body: some View {
    OnBoardingView(onBoarding) {}
      .tint(Color(red: 0.41, green: 0.72, blue: 0.95))
      .preferredColorScheme(.dark)
  }
}
```

## Journal

> [!NOTE]
> This view is using an `banner` image style with the default aspect ratio and a feature list.

![Cover Journal](https://github.com/mlbonniec/OnBoardingKit/assets/29955402/471e1483-8325-4dc3-8def-0b9e19ee34b2)

`JournalOnBoarding.swift`
```swift
import OnBoardingKit
import SwiftUI

struct JournalOnBoarding: OnBoarding {
  var image: ImageStyle? {
    .banner(Image(.Banners.journal))
  }

  var title: Text {
    Text("Welcome to Journal")
  }

  var features: [Feature] {
    [
      Feature(
        image: Image(systemName: "person.fill.checkmark"),
        description: Text("Write about your day and add photos, places, and more.")
      ),
      Feature(
        image: Image(systemName: "lock.fill"),
        description: Text("Lock your journal to keep it private.")
      ),
      Feature(
        image: Image(systemName: "calendar.badge.clock"),
        description: Text("Schedule time for writing and make it a habit.")
      )
    ]
  }

  var button: Text {
    Text("Continue")
  }
}
```

`ContentView.swift`
```swift
import SwiftUI
import OnBoardingKit

struct ContentView: View {
  private let onBoarding: OnBoarding = JournalOnBoarding()

  var body: some View {
    OnBoardingView(onBoarding) {}
      .tint(Color(red: 0.33, green: 0.32, blue: 0.82))
  }
}
```