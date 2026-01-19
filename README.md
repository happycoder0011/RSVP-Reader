# RSVP® — Kinetic Reading Machine

A bold, high-contrast brutalist RSVP (Rapid Serial Visual Presentation) PDF reader with kinetic typography, marquee effects, and advanced navigation features. Designed with a striking orange/black aesthetic inspired by brutalist design principles.

## Design System

**Kinetic Orange Brutalist Aesthetic:**
- 🧡 High-contrast orange (#FF4D00) and black color scheme
- 🔤 Massive kinetic typography (18vw hero text)
- 📊 Space Grotesk & Space Mono fonts
- ✨ CSS-based marquee scrolling effects
- 🎭 Brutalist UI components
- 💫 Smooth cubic-bezier animations

## Features

### Core Reading Features
- 📄 **PDF Upload & Processing**: Upload any text-based PDF document
- 🚀 **RSVP Speed Reading**: Words displayed one at a time in massive typography
- ⚡ **Variable Speed**: 100-1000 WPM with live speed adjustment
- 🎯 **Center Focus Line**: Visual guide for optimal eye positioning
- ⏯️ **Playback Controls**: Play, pause, reset, and change file
- 📊 **Real-time Progress**: Visual progress bar with word count and time remaining

### Persistence & Storage
- 💾 **Auto-Save**: Progress saved every 5 seconds automatically
- 🔄 **Resume Reading**: Continue exactly where you left off
- 📚 **Reading Library**: Track up to 10 recently read PDFs
- ⚙️ **Saved Preferences**: Reading speed remembered across sessions
- 🏪 **localStorage Based**: All data stored locally in browser

### Navigation Features
- 🔖 **Custom Bookmarks**: Add named bookmarks at any position
- 📑 **Smart Chapter Detection**: Automatically detects chapters, sections, parts
- 🎯 **Quick Jump**: Jump directly to any word number
- 🗂️ **Table of Contents**: Navigate through detected chapters
- 🎛️ **Sidebar Navigation**: Three-tab interface (Library, Chapters, Bookmarks)

### Brutalist UI Components
- ☰ **Circular Toggle**: Animated hamburger menu with rotation
- 💊 **Pill-Shaped Nav**: Floating navigation with backdrop blur
- 🎨 **Kinetic Word Display**: Massive uppercase typography with pulse animation
- 📻 **Marquee Sections**: Infinite scrolling text in opposite directions
- 🎯 **Orange Accent Borders**: 4px solid borders throughout
- ⚫ **Black Sidebar**: High-contrast navigation panel

## How to Use

### Getting Started

1. **Open the App**: Open `index.html` in a modern web browser
2. **Upload or Resume**:
   - Click "Continue Reading →" if you have a previous session
   - Or click "Choose PDF" to upload a new document

### Reading Interface

**Hero Section:**
- Massive "RSVP®" branding
- Subtitle: "Kinetic Reading Machine"

**Marquee Section:**
- Dual kinetic marquees with "SPEED READ • RAPID VISUAL"
- Reverse scrolling "KINETIC READING • PDF VELOCITY"
- Skewed design (-2deg) for brutalist aesthetic

**Word Display:**
- Words appear in 12vw uppercase typography
- Orange background with black text
- Center vertical guideline
- Pulse animation on word change

### Controls

**Main Buttons:**
- ▶ Play: Start kinetic reading
- ⏸ Pause: Pause and auto-save progress
- ↻ Reset: Go back to beginning
- ⇄ Change: Load different PDF

**Speed Control:**
- Slider: 100-1000 WPM
- Live WPM display in orange
- Saves preference automatically

**Sidebar (☰):**
- **Library Tab**: View all saved PDFs with progress
- **Chapters Tab**: Quick jump input + chapter list
- **Bookmarks Tab**: Custom bookmarks with delete

### Keyboard & Interaction

**Hover Effects:**
- Buttons lift up on hover (translateY)
- Sidebar items slide right (translateX)
- Toggle button rotates 90°

**Click Interactions:**
- Bookmark button adds custom marker
- Chapter/bookmark items jump to position
- Library items load full document state

## Design Philosophy

### Brutalism Principles Applied

1. **Raw & Bold**: No subtle shadows, pure black/orange contrast
2. **Massive Typography**: Text as visual element (4rem - 12rem)
3. **Geometric Shapes**: Circular buttons, pill navigation, rectangular blocks
4. **High Contrast**: Orange (#FF4D00) on black, white on black
5. **Kinetic Motion**: Marquees, pulses, rotations
6. **Functional Brutality**: Every element has clear purpose

### Typography Hierarchy

```
Hero Title:    18vw (clamp 4rem-12rem) • Space Grotesk 900
Marquee Text:  10vw (clamp 3rem-8rem) • Space Grotesk 900
Word Display:  12vw (clamp 3rem-10rem) • Space Grotesk 900
Section Title:  6vw (clamp 2rem-4rem) • Space Grotesk 900
Body Text:     1rem • Space Mono 700
Labels:        0.875rem • Space Mono 700
```

### Color Palette

```css
--orange: #FF4D00  /* Primary brand color */
--black:  #0a0a0a  /* Deep black background */
--white:  #ffffff  /* High contrast text */

Accent Colors:
- Green: #00ff00 (success, play button)
- Red:   #ff0000 (error, delete actions)
```

### Animation Timing

```css
Cubic Bezier: cubic-bezier(0.4, 0, 0.2, 1)
Word Pulse:   0.1s
Fade In:      0.3s - 0.5s
Marquee:      20s linear infinite
Hover:        0.3s
```

## Technical Details

### Architecture

**Single Page Application:**
- Pure HTML/CSS/JavaScript
- No build process required
- Self-contained in one file

**Storage System:**
```javascript
StorageManager {
  - saveCurrentSession()
  - getLibrary()
  - savePreferences()
  - All localStorage based
}
```

**Chapter Detection:**
```javascript
ChapterDetector {
  - Pattern matching: "Chapter 1", "Section A", etc.
  - Roman numerals: "Chapter I", "Part IV"
  - Number headers: "1. Introduction"
  - ALL CAPS HEADINGS
  - Fallback: 0%, 25%, 50%, 75% markers
}
```

### Performance

- **PDF Processing**: PDF.js library (Mozilla)
- **Animations**: CSS @keyframes (GPU accelerated)
- **Storage**: ~5-10MB per PDF in localStorage
- **Library Limit**: 10 documents max
- **Auto-save**: Every 5 seconds (debounced)

### Browser Support

✅ Chrome/Edge (recommended)
✅ Firefox
✅ Safari
✅ Opera
✅ Brave

**Requirements:**
- JavaScript enabled
- localStorage available
- CSS animations supported
- Modern CSS (clamp, gap, backdrop-filter)

## File Structure

```
RV-Reader/
├── index.html          # Complete application (1549 lines)
│   ├── <style>        # Brutalist CSS (lines 10-835)
│   ├── <body>         # HTML structure (lines 837-977)
│   └── <script>       # JavaScript logic (lines 980-1547)
├── README.md          # This file
└── FEATURES.md        # Technical feature documentation
```

## Usage Tips

### Speed Reading Guide

**WPM Recommendations:**
- Beginner: 200-300 WPM (comfortable pace)
- Intermediate: 300-500 WPM (trained readers)
- Advanced: 500-800 WPM (speed readers)
- Expert: 800-1000 WPM (competitive)

**Best Practices:**
1. Start at 250 WPM, gradually increase
2. Focus on the center vertical line
3. Avoid subvocalization (mental narration)
4. Use bookmarks for important passages
5. Take breaks every 20-30 minutes
6. Practice consistently

### Bookmarking Strategy

```
Examples:
- "Resume Here" - Pick up reading later
- "Important Quote" - Mark key insights
- "Research This" - Topics to explore
- "Chapter Start" - Manual chapter markers
- "25% Done" - Progress milestones
```

### Navigation Shortcuts

1. **Quick Jump**: Enter word number directly in Chapters tab
2. **Percentage Jump**: Use detected % sections
3. **Chapter Navigation**: Click any auto-detected chapter
4. **Bookmark Jumps**: One-click to saved positions
5. **Library Switch**: Load any recent document instantly

## Customization

### Change Orange Color

```css
:root {
    --orange: #FF4D00; /* Change to your brand color */
}
```

### Adjust Typography Sizes

```css
.hero-title {
    font-size: clamp(4rem, 18vw, 12rem); /* min, scale, max */
}

.word {
    font-size: clamp(3rem, 12vw, 10rem); /* reading display */
}
```

### Modify Speed Range

```html
<input
    type="range"
    id="speedSlider"
    min="100"    <!-- Change minimum WPM -->
    max="1000"   <!-- Change maximum WPM -->
    value="300"  <!-- Change default WPM -->
    step="50"    <!-- Change increment -->
>
```

### Add Custom Fonts

```html
<link href="https://fonts.googleapis.com/css2?family=Your+Font:wght@700;900&display=swap" rel="stylesheet">
```

```css
body {
    font-family: 'Your Font', sans-serif;
}
```

## Troubleshooting

### PDF Won't Load
- Ensure PDF contains extractable text (not scanned images)
- Check file size (very large PDFs may be slow)
- Try different PDF
- Check browser console for errors

### Marquee Not Scrolling
- Ensure CSS animations are enabled in browser
- Try hard refresh (Cmd+Shift+R / Ctrl+Shift+R)
- Check if prefers-reduced-motion is disabled

### Progress Not Saving
- Enable localStorage in browser settings
- Don't use private/incognito mode
- Check storage quota (Settings → Privacy → Site Data)

### Sidebar Not Toggling
- Check JavaScript is enabled
- Try clicking the ☰ button again
- Refresh page if stuck

### Performance Issues
- Close other browser tabs
- Clear browser cache
- Try smaller PDF
- Reduce animation quality in browser settings

## Privacy & Security

**100% Local:**
- No server connections
- No analytics or tracking
- No data collection
- No cookies
- No external APIs (except Google Fonts)

**Data Storage:**
- All in browser localStorage
- Never leaves your device
- Clear anytime via browser settings
- No cloud sync

**File Processing:**
- PDFs processed client-side
- Text extraction via PDF.js
- No file uploads to servers
- Complete privacy

## Use Cases

Perfect for:
- 📖 Speed reading books and articles
- 🎓 Student studying and textbooks
- 📝 Research paper review
- 💼 Business document scanning
- 📰 News consumption
- 📄 Report analysis
- 🧠 Cognitive training
- ⚡ Productivity optimization

## Future Enhancements

Potential additions:
- Keyboard shortcuts (Space, arrows, B for bookmark)
- Reading statistics dashboard
- Export bookmarks as JSON
- Dark mode toggle (would be less brutalist)
- Custom color themes
- Audio narration
- Reading goals/achievements
- Multi-language support
- PDF annotations
- Cloud sync option

## Credits

**Design Inspiration:**
- Brutalist web design movement
- Superdesign kinetic portfolio reference
- Swiss typography principles

**Technologies:**
- PDF.js by Mozilla
- Space Grotesk & Space Mono fonts by Google Fonts
- Pure CSS animations

**Philosophy:**
- "Form follows function" (Bauhaus)
- "Less is more" (Mies van der Rohe)
- "Brutally honest design" (Raw aesthetics)

## License

Free to use and modify for personal and commercial projects.

---

## Quick Start

```bash
# No installation needed!
# Just open the file:

# macOS
open index.html

# Linux
xdg-open index.html

# Windows
start index.html

# Or drag and drop index.html into your browser
```

---

**RSVP® — Read Faster, Remember More** 🧡⚫

*Built with brutalist principles • Powered by kinetic typography • Designed for speed*
