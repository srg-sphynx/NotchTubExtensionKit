# NotchTubExtensionKit

A Swift SDK that enables third-party macOS applications to display custom live activities and lock screen widgets inside [NotchTub](https://github.com/srg-sphynx/NotchTub).

## Overview

NotchTubExtensionKit provides a simple API for developers to integrate their apps with the NotchTub notch experience. You can display:

- **Live Activities** - Real-time status updates in the notch area
- **Lock Screen Widgets** - Persistent widgets on the lock screen
- **Notch Experiences** - Custom interactive content in the notch

## Installation

### Swift Package Manager

Add NotchTubExtensionKit to your project using Swift Package Manager:

```swift
dependencies: [
    .package(url: "https://github.com/srg-sphynx/NotchTubExtensionKit.git", branch: "main")
]
```

Then add `NotchTubExtensionKit` to your target's dependencies:

```swift
.target(
    name: "YourApp",
    dependencies: ["NotchTubExtensionKit"]
)
```

## Quick Start

### 1. Import the Framework

```swift
import NotchTubExtensionKit
```

### 2. Create a Live Activity

```swift
let descriptor = AtollLiveActivityDescriptor(
    id: "my-activity",
    title: "Download Progress",
    subtitle: "Downloading file.zip",
    icon: .system("arrow.down.circle.fill"),
    progress: AtollProgressIndicator(value: 0.65, total: 1.0)
)

try AtollClient.shared.presentLiveActivity(descriptor)
```

### 3. Update the Activity

```swift
descriptor.progress = AtollProgressIndicator(value: 0.85, total: 1.0)
try AtollClient.shared.updateLiveActivity(descriptor)
```

### 4. Dismiss the Activity

```swift
try AtollClient.shared.dismissLiveActivity(id: "my-activity")
```

## API Reference

### AtollClient

The main interface for communicating with NotchTub.

| Method | Description |
|--------|-------------|
| `presentLiveActivity(_:)` | Display a new live activity |
| `updateLiveActivity(_:)` | Update an existing activity |
| `dismissLiveActivity(id:)` | Remove an activity |
| `presentLockScreenWidget(_:)` | Display a lock screen widget |
| `dismissLockScreenWidget(id:)` | Remove a widget |

### AtollLiveActivityDescriptor

Describes a live activity to display.

| Property | Type | Description |
|----------|------|-------------|
| `id` | `String` | Unique identifier |
| `title` | `String` | Main title text |
| `subtitle` | `String?` | Secondary text |
| `icon` | `AtollIconDescriptor` | Icon to display |
| `progress` | `AtollProgressIndicator?` | Optional progress bar |
| `tintColor` | `AtollColorDescriptor?` | Accent color |
| `priority` | `AtollLiveActivityPriority` | Display priority |

### AtollIconDescriptor

Specifies an icon for display.

```swift
// SF Symbol
let icon = AtollIconDescriptor.system("star.fill")

// Custom image from bundle
let icon = AtollIconDescriptor.bundle("MyIcon", bundle: .main)

// Remote URL
let icon = AtollIconDescriptor.url(URL(string: "https://example.com/icon.png")!)
```

### AtollColorDescriptor

Specifies a color for theming.

```swift
// System color
let color = AtollColorDescriptor.system(.blue)

// Custom RGB
let color = AtollColorDescriptor.rgb(red: 0.2, green: 0.6, blue: 1.0)

// Hex code
let color = AtollColorDescriptor.hex("#3399FF")
```

## Requirements

- macOS 13.0+
- Swift 5.9+
- NotchTub installed on the user's Mac

## License

This project is licensed under the GPL-3.0 License - see the [LICENSE](LICENSE) file for details.

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.
