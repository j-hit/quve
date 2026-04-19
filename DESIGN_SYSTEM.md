# Quve App - Design System Documentation

## Project Overview

Quve is an iOS music cue point manager app built with Swift and UIKit. It allows users to mark and manage cue points in their music library.

## 1. Token Definitions

### Colors

The app uses a custom color palette defined in `DetailViewController.swift`:

```swift
let lightRed = UIColor(red:0.84, green:0.26, blue:0.33, alpha:1.0)    // #D74254
let darkViolet = UIColor(red:0.45, green:0.33, blue:0.40, alpha:1.0)  // #735466
let lightBlue = UIColor(red:0.46, green:0.66, blue:0.73, alpha:1.0)   // #75A8BA
let goldYellow = UIColor(red:0.96, green:0.80, blue:0.02, alpha:1.0)  // #F5CC05
let creme = UIColor(red:0.96, green:0.97, blue:0.85, alpha:1.0)       // #F5F7D9
```

**Color Usage:**

- Primary background: White (#FFFFFF)
- Accent colors: Rotating palette for visual variety
- Secondary background: Light Blue (#75A8BA) for image placeholders

### Typography

UIKit Dynamic Type system with standard text styles:

| Element     | Style                       | Usage                                      |
| ----------- | --------------------------- | ------------------------------------------ |
| Track Name  | `UICTFontTextStyleTitle2`   | Primary track title in list                |
| Artist Name | `UICTFontTextStyleTitle3`   | Artist name, cue descriptions, time ranges |
| Cue Count   | `UICTFontTextStyleCaption1` | Small metadata text                        |

### Spacing

Standard UIKit Auto Layout spacing:

- **Table cell padding**: 8pt margins
- **Image-to-text spacing**: 15pt
- **Vertical stack spacing**: 5pt between labels
- **Cell height**:
  - Track cells: 82pt
  - Cue point cells: 74pt

### Corner Radius

- **Add Cue Button**: 10pt corner radius

## 2. Component Library

### TrackTableViewCell

**File**: `quve/TrackTableViewCell.swift`

**Structure**:

```
┌─────────────────────────────────────────┐
│ [70x70]  Track Name                     │
│ Artwork  Artist Name          # cues    │
└─────────────────────────────────────────┘
```

**Elements**:

- `artworkImage`: UIImageView (70x70pt)
- `trackNameLabel`: UILabel (Title2)
- `artistNameLabel`: UILabel (Title3)
- `cueCountLabel`: UILabel (Caption1, right-aligned)

**Layout**:

- Horizontal stack with artwork on left
- Vertical stack for text elements
- Nested horizontal stack for artist + cue count

### CuepointTableViewCell

**File**: `quve/CuepointTableViewCell.swift`

**Structure**:

```
┌─────────────────────────────────────────┐
│ [50x50]  Cue Description                │
│ Image    00:15 - 01:25                  │
└─────────────────────────────────────────┘
```

**Elements**:

- `cuepointImage`: UIImageView (50x50pt, colored background)
- `cuepointDescriptionLabel`: UILabel (Title3)
- `cuepointTimeRangeLabel`: UILabel (Title3)

**Layout**:

- Similar to TrackTableViewCell but smaller image
- Vertical stack for labels

## 3. Frameworks & Libraries

### UI Framework

- **UIKit** - Native iOS framework
- **Storyboards** - Interface Builder for UI layout
- **Auto Layout** - Constraint-based layout system

### Core Frameworks

- **MediaPlayer** - Music library access
- **CoreData** - Local data persistence

### Build System

- **Xcode** - Native iOS development environment
- **Swift** - Primary programming language

## 4. Asset Management

### Location

- `quve/Assets.xcassets/` - Asset catalog

### Asset Types

- **AppIcon.appiconset** - Application icon
- **Cue.imageset** - Cue point icon
- **Cuepoints.imageset** - Tab bar icon
- **Settings.imageset** - Settings icon

### Asset References

- Images referenced by name through UIImage
- Artwork loaded dynamically from MediaPlayer framework
- Placeholder colors used for missing artwork

## 5. Icon System

### Storage

Icons stored in `Assets.xcassets/` as image sets

### Naming Convention

- Descriptive names (e.g., "Cuepoints", "Settings")
- No specific prefix convention
- Tab bar icons named after their function

### Usage

```swift
// Tab bar item
tabBarItem = UITabBarItem(title: "Cuepoints", image: UIImage(named: "Cuepoints"), tag: 0)
```

## 6. Styling Approach

### Layout System

- **Storyboards** - Visual layout in Interface Builder
- **Auto Layout** - Programmatic constraints
- **Stack Views** - UIStackView for flexible layouts

### Styling

- Native UIKit appearance APIs
- Inline styling in view controllers
- No CSS or web-based styling

### Responsive Design

- Auto Layout constraints
- Size classes for iPad/iPhone adaptation
- Split View Controller for master-detail pattern

## 7. Project Structure

```
quve/
├── quve/
│   ├── AppDelegate.swift              # App lifecycle
│   ├── CoreDataStack.swift            # Data persistence
│   ├── CuePointManager.swift          # Business logic
│   │
│   ├── View Controllers/
│   │   ├── MasterViewController.swift  # Track list
│   │   ├── DetailViewController.swift  # Cue points list
│   │   └── AddCueViewController.swift  # Add cue UI
│   │
│   ├── Views/
│   │   ├── TrackTableViewCell.swift
│   │   └── CuepointTableViewCell.swift
│   │
│   ├── CoreData/
│   │   ├── Track.swift
│   │   ├── Track+CoreDataProperties.swift
│   │   ├── CuePoint.swift
│   │   └── CuePoint+CoreDataProperties.swift
│   │
│   ├── Base.lproj/
│   │   ├── Main.storyboard           # UI layouts
│   │   ├── LaunchScreen.storyboard
│   │   └── Localizable.strings
│   │
│   └── Assets.xcassets/              # Images, icons
│
├── quve.xcodeproj/                   # Xcode project files
├── quveTests/                        # Unit tests
└── quveUITests/                      # UI tests
```

## App Architecture

### Navigation Pattern

- **Split View Controller** - iPad master-detail
- **Navigation Controller** - iPhone push navigation
- **Tab Bar** - Multiple root views

### Data Flow

1. CuePointManager (Singleton) - Central business logic
2. CoreData - Persistent storage
3. MediaPlayer - Music library integration
4. View Controllers - UI updates via delegates

### Screen Flow

```
Tab Bar
├── Cuepoints Tab
│   └── Master (Track List)
│       └── Detail (Cue Points for Track)
└── Add Cue Tab
    └── AddCueViewController
```

## Figma Integration Guidelines

### Component Mapping

When creating Figma designs, use these component patterns:

1. **Track List Item**
   - Frame: 600×82pt
   - Artwork: 70×70pt square
   - Text hierarchy: Title2 → Title3 → Caption1

2. **Cue Point Item**
   - Frame: 600×74pt
   - Icon: 50×50pt square with colored background
   - Text hierarchy: Title3 → Title3

3. **Buttons**
   - Corner radius: 10pt
   - Background: Can be image or solid color

### Design Tokens for Figma

```
Colors:
  primary/light-red: #D74254
  primary/dark-violet: #735466
  primary/light-blue: #75A8BA
  primary/gold-yellow: #F5CC05
  primary/creme: #F5F7D9
  background/white: #FFFFFF

Spacing:
  xs: 5pt
  sm: 8pt
  md: 15pt

Corner Radius:
  button: 10pt

Typography:
  title-large: SF Pro Title2 (22pt)
  title-medium: SF Pro Title3 (20pt)
  caption: SF Pro Caption1 (12pt)
```
