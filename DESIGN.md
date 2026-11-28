# Design System

## Framework

- The client is a WPF app with the default Windows theme. There are no custom styles, templates, or theme dictionaries beyond [`Assets.xaml`](src/Chatterbox/Resources/Assets.xaml).
- The main window binds its enabled states to [`MainViewModel`](src/Chatterbox/ViewModels/MainViewModel.cs) through [`BaseViewModel`](src/Chatterbox/ViewModels/BaseViewModel.cs). Most other logic lives in the window's code-behind.

## Layout

[`MainWindow.xaml`](src/Chatterbox/Views/MainWindow.xaml) is a single window, centered on screen with a minimum size of 500 × 300, laid out in a grid with a 10 px margin and 5 px gaps.

- **Connection Bar**: Username, IP address, and port fields with a Connect button that switches to Disconnect.
- **Message List**: A list box where each item shows a 30 px avatar, a `Name @ Time` line, and the message text.
- **Message Bar**: A message field with a Send button, which is the default button so Enter sends.

## Assets

Images live in [`src/Chatterbox/Resources/Assets/`](src/Chatterbox/Resources/Assets) and are registered as `BitmapImage` resources.

| Resource       | File          | Used For                  |
| -------------- | ------------- | ------------------------- |
| `IconImage`    | `Icon.png`    | Client notices            |
| `ServerImage`  | `Server.png`  | Server announcements      |
| `UnknownImage` | `Unknown.png` | Messages without a sender |
| `UserImage`    | `User.png`    | User messages             |

The application icons are `Icon.ico` in each app's `Resources` folder.

## Colors

The app uses system colors. The icon's purple (about `#6a61ae`) and orange (about `#e49541`) are the brand colors, used in the [banner](banner.png).
