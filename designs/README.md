# Quve Design System

Wireframes, mockups, and high-fidelity designs for the Quve music cue point manager iOS app.

## 📁 Files

### 🎨 Design Iterations

1. **[wireframe.html](wireframe.html)** - Low-fidelity structural wireframe
   - Basic layout and information architecture
   - Content hierarchy and navigation flow
   - Placeholder elements for artwork and icons

2. **[mockup.html](mockup.html)** - Medium-fidelity mockup
   - Refined visual hierarchy
   - Color palette application
   - Interactive hover states
   - Gradient artwork placeholders

3. **[high-fidelity.html](high-fidelity.html)** - Production-ready high-fidelity design
   - Complete animations and micro-interactions
   - Glassmorphism and atmospheric effects
   - Rich visual details and depth
   - Custom typography (Syne + DM Sans)
   - Smooth transitions and transforms

4. **[index.html](index.html)** - Design system overview and navigation

## 🎯 Usage

Open `index.html` in your browser to see the complete design system overview and navigate to each design iteration.

Alternatively, open any individual HTML file directly:

```bash
# From the designs directory
open wireframe.html
open mockup.html
open high-fidelity.html
```

## 🎨 Design Features

### Color Palette

- **Light Red**: #D74254 - Primary accent and energy
- **Dark Violet**: #735466 - Secondary depth
- **Light Blue**: #75A8BA - Calm interactive states
- **Gold Yellow**: #F5CC05 - Highlight and emphasis
- **Creme**: #F5F7D9 - Subtle backgrounds

### Typography

- **Display Font**: Syne (Bold, geometric, modern)
- **Body Font**: DM Sans (Clean, readable, professional)

### Key Screens

#### 1. Track List View

- Displays user's music library with cue points
- Shows album artwork, track name, artist, and cue count
- Sortable and editable list
- Tap to view track details

#### 2. Cue Points Detail View

- Timeline of cue points for selected track
- Visual markers with color-coded categories
- Time ranges for each cue point
- Add new cue points

#### 3. Add Cue View

- Large interactive button with album artwork
- Shows currently playing track
- Tap to create cue point at current playback position

## 🛠 Technical Details

### Animations

- Staggered screen entrance animations
- Smooth cubic-bezier easing curves
- Hover state transformations
- Scale, rotate, and translate effects
- Gradient shimmer effects

### Layout

- CSS Grid for responsive layouts
- Flexbox for component composition
- Auto-layout spacing system
- Glassmorphism with backdrop filters
- Layered depth with shadows

### Interactions

- Hover states on all interactive elements
- Click/tap feedback animations
- Smooth color transitions
- Shadow depth changes
- Scale transformations

## 📱 Responsive Design

Designs are optimized for:

- iPhone screens (375px - 414px width)
- iPad viewing (larger breakpoints)
- Desktop preview (grid layout adapts)

## 🎵 Example Data

The designs use example albums:

- **Good Kid, M.A.A.D City** - Kendrick Lamar
- **Blonde** - Frank Ocean
- **Channel Orange** - Frank Ocean
- **To Pimp a Butterfly** - Kendrick Lamar
- **DAMN.** - Kendrick Lamar
- **Purple Rain** - Prince

Example cue points include:

- Intro sections
- Verses and choruses
- Beat switches
- Bridges and outros

## 🔗 Integration with Figma

These HTML designs can be:

1. **Viewed in browser** for team review and feedback
2. **Screenshot for Figma import** - Take high-quality screenshots and import as reference images
3. **Inspected for measurements** - Use browser dev tools to extract exact spacing, colors, and dimensions
4. **Used as design specs** - Reference the CSS for exact color values, font sizes, and spacing

## 📋 Next Steps

1. Review designs in browser
2. Take screenshots of preferred design iteration
3. Import screenshots into Figma file: [Legacy App](https://www.figma.com/design/P8RSNzZ0BKzASNCvVnQpQN/Legacy-App?node-id=0-1)
4. Use as reference to create Figma components
5. Extract design tokens from CSS variables
6. Build out Figma design system

## 📄 Additional Documentation

- [DESIGN_SYSTEM.md](../DESIGN_SYSTEM.md) - Complete design system documentation
- [FIGMA_SPEC.md](../FIGMA_SPEC.md) - Step-by-step Figma creation guide

---

**Created**: April 19, 2026  
**Platform**: iOS (Swift, UIKit)  
**Design Tools**: HTML/CSS, Figma  
**Status**: Ready for Figma implementation
