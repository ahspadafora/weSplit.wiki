**Topics covered**
# 1. Understanding the basic structure of a SwiftUI app
*  AppDelegate.swift
    * Contains code for managing your app

*  SceneDelegate.swift
    * Contains code for launching one window of your app (applies more to iPad apps)

*  ContentView.swift
    * Contains the initial user interface

*  Assets.xcassets
    * an asset catalog, a collection of graphics you want to use in your app

*  LaunchScreen.storyboard
    * a visual editor for creating the launch screen of your app

*  Info.plist
    * a collection of values that describe to the system how your app works, which version it is, which Device orientations etc.

*  Preview Content
    * this is another asset catalog, this time specifically for example images you want to use when you’re designing your user interfaces, to give you an idea of how they might look when the program is running.


# 2. Creating a form

To create a form in SwiftUI simply declare a form view within the body of your view
`
>      var body: some View {
>          Form {
>              Text("Hello World!")
>          }
>      }
`

# 3. Adding a navigation bar
# 4. Modifying program state
# 5. Binding state to user interface controls
# 6. Creating views in a loop


