# Quve App - Figma Design Specification

Use this guide to manually recreate the Quve UI in Figma: https://www.figma.com/design/P8RSNzZ0BKzASNCvVnQpQN/Legacy-App?node-id=0-1

## Color Variables

Create these color styles in Figma:

| Name                  | Hex     | RGB                |
| --------------------- | ------- | ------------------ |
| primary/light-red     | #D74254 | rgb(215, 66, 84)   |
| primary/dark-violet   | #735466 | rgb(115, 84, 102)  |
| primary/light-blue    | #75A8BA | rgb(117, 168, 186) |
| primary/gold-yellow   | #F5CC05 | rgb(245, 204, 5)   |
| primary/creme         | #F5F7D9 | rgb(245, 247, 217) |
| background/white      | #FFFFFF | rgb(255, 255, 255) |
| background/light-blue | #92A9D1 | rgb(146, 169, 209) |

## Typography Styles

Create these text styles (using SF Pro or similar system font):

| Style Name   | Font Size | Weight   | Line Height |
| ------------ | --------- | -------- | ----------- |
| title-large  | 22pt      | Semibold | 28pt        |
| title-medium | 20pt      | Regular  | 24pt        |
| body         | 17pt      | Regular  | 22pt        |
| caption      | 12pt      | Regular  | 16pt        |

## Spacing System

Create these spacing variables:

- **xs**: 5pt
- **sm**: 8pt
- **md**: 15pt
- **lg**: 20pt

## Component 1: Track List Cell

**Frame Size**: 600 × 82pt

### Layout

```
┌──────────────────────────────────────────────────────────┐
│  ┌────────┐                                              │
│  │        │  Track Name (title-large)             2 cues │
│  │ 70×70  │  Artist Name (title-medium)         (caption)│
│  │Artwork │                                              │
│  └────────┘                                              │
└──────────────────────────────────────────────────────────┘
```

### Elements

1. **Artwork Image**
   - Size: 70 × 70pt
   - Position: 8pt from left, vertically centered
   - Fill: Image or placeholder gray

2. **Track Name Label**
   - Style: title-large
   - Color: Black
   - Position: 15pt right of artwork, 8pt from top

3. **Artist Name Label**
   - Style: title-medium
   - Color: Black
   - Position: Below track name, 5pt spacing

4. **Cue Count Label**
   - Style: caption
   - Color: Black
   - Position: Right-aligned, 8pt from right edge
   - Baseline-aligned with artist name

### Auto Layout

- Direction: Horizontal
- Padding: 8pt all sides
- Gap between artwork and text: 15pt
- Inner text stack: Vertical, 5pt gap

---

## Component 2: Cue Point Cell

**Frame Size**: 600 × 74pt

### Layout

```
┌──────────────────────────────────────────────────────────┐
│  ┌────┐                                                  │
│  │    │  Verse 2 starts (title-medium)                  │
│  │50× │  00:15 - 01:25 (title-medium)                   │
│  │50  │                                                  │
│  └────┘                                                  │
└──────────────────────────────────────────────────────────┐
```

### Elements

1. **Cue Point Icon**
   - Size: 50 × 50pt
   - Position: 8pt from left, vertically centered
   - Fill: One of the palette colors (rotating)
   - Note: Can be a solid colored square or image

2. **Description Label**
   - Style: title-medium
   - Color: Black
   - Position: 15pt right of icon, 8pt from top

3. **Time Range Label**
   - Style: title-medium
   - Color: Black
   - Position: Below description, 5pt spacing
   - Format: "MM:SS - MM:SS"

### Auto Layout

- Direction: Horizontal
- Padding: 8pt all sides
- Gap between icon and text: 15pt
- Inner text stack: Vertical, 5pt gap

---

## Component 3: Add Cue Button

**Frame Size**: Variable (can be full width)

### Properties

- Corner Radius: 10pt
- Background: Image (album artwork) or solid color
- Overlay: Optional blur effect
- Labels: Track name and artist name overlaid on button

---

## Screen 1: Master View (Track List)

**Canvas**: 375 × 667pt (iPhone 8 size) or 414 × 896pt (iPhone 11)

### Navigation Bar

- Title: "Cuepoints"
- Left Button: "Sort"
- Right Button: "Edit"
- Height: 44pt + status bar (20pt)

### Content

- Table view with Track List Cell components
- Background: White

### Example Data

1. **Track 1**
   - Artwork: Placeholder image
   - Track: "Gold digger"
   - Artist: "Kanye West, RZA, Pusha T, Big Sean & Michael Jackson"
   - Cues: "2 cues"

2. **Track 2**
   - Artwork: Placeholder image
   - Track: "Your Song Title"
   - Artist: "Artist Name"
   - Cues: "5 cues"

---

## Screen 2: Detail View (Cue Point List)

**Canvas**: 375 × 667pt (iPhone 8 size)

### Navigation Bar

- Title: "[Track Name] - [Artist Name]"
- Left Button: Back button
- Height: 44pt + status bar

### Content

- Table view with Cue Point Cell components
- Background: White

### Example Data

1. **Cue Point 1**
   - Icon: Light Blue (#75A8BA)
   - Description: "Intro"
   - Time: "00:00 - 00:15"

2. **Cue Point 2**
   - Icon: Light Red (#D74254)
   - Description: "Verse 1"
   - Time: "00:15 - 00:45"

3. **Cue Point 3**
   - Icon: Gold Yellow (#F5CC05)
   - Description: "Chorus"
   - Time: "00:45 - 01:10"

4. **Cue Point 4**
   - Icon: Dark Violet (#735466)
   - Description: "Verse 2"
   - Time: "01:10 - 01:35"

---

## Screen 3: Add Cue View

**Canvas**: 375 × 667pt

### Content

- Centered button with album artwork background
- Corner radius: 10pt
- Track name label (white text with shadow)
- Artist name label (white text with shadow)
- Button size: ~300 × 300pt, centered

---

## Implementation Steps

1. **Set up Figma File**
   - Create color styles from the table above
   - Create text styles for typography
   - Create spacing variables

2. **Create Components**
   - Build Track List Cell as a component with variants
   - Build Cue Point Cell as a component with variants
   - Make them responsive using Auto Layout

3. **Create Screens**
   - Create Master View frame
   - Add navigation bar
   - Populate with Track List Cell instances
4. **Repeat for Other Screens**
   - Detail View with Cue Point Cells
   - Add Cue View with button

5. **Create Prototype**
   - Link Master → Detail on cell tap
   - Link Detail → Master on back button
   - Add tab bar navigation if desired

---

## Notes

- The app uses iOS standard UI components (UITableView, UINavigationBar)
- Keep designs aligned to 8pt grid where possible
- Use Auto Layout in Figma for responsive components
- Consider creating both light mode versions (dark mode not in original app)
- The storyboard defines exact constraints which can be recreated in Figma

## Reference Files

- Storyboard: `quve/Base.lproj/Main.storyboard`
- Track Cell: `quve/TrackTableViewCell.swift`
- Cue Cell: `quve/CuepointTableViewCell.swift`
- Colors: `quve/DetailViewController.swift` (lines 18-22)
