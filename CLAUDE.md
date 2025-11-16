# CLAUDE.md - AI Assistant Guide for HoloMat2

**Last Updated:** 2025-11-16
**Version:** 1.0

---

## Purpose of This Document

This document provides AI assistants (like Claude, ChatGPT, etc.) with comprehensive context about the HoloMat2 codebase, its architecture, development patterns, and conventions. Use this as a reference when helping developers work on this project.

---

## Project Overview

**HoloMat2** is a Pygame-based touchscreen launcher and application suite designed for large-format interactive displays (1920x1080) with capacitive touch input. The system features:

- Circular icon-based home screen with animations
- 8 application slots (6 implemented, 2 placeholders)
- Custom touch coordinate mapping for rotated/inverted displays
- Audio feedback system
- Modular app architecture

**Target Hardware:**
- 1920x1080 display (likely 7-10 inch touchscreen or larger mat)
- Capacitive touchscreen (rotated/inverted coordinates)
- Audio output capability
- Optional: webcam (for App 2)
- Optional: microphone (for App 4)

---

## Repository Structure

```
HoloMat2/
├── home_screen.py          # Main launcher application (entry point)
├── requirements.txt        # Python dependencies (INCOMPLETE)
├── README.md              # User-facing documentation
├── UPDATES.md             # Status report (see for detailed analysis)
├── CLAUDE.md              # This file
├── logo.jpg               # Home button logo
├── audio/                 # Sound effects
│   ├── startup.wav
│   ├── home.wav
│   ├── confirmation.wav
│   ├── reject.wav
│   ├── back.wav
│   ├── quick_click.wav
│   ├── drawing.wav
│   └── recording_start.mp3
└── apps/                  # Application modules
    ├── app_1/             # Measurement Tool (WORKING)
    │   ├── app_1.py
    │   └── app_1.jpg
    ├── app_2/             # Depth Scanner (BROKEN - needs camera_manager)
    │   ├── app_2.py
    │   └── app_2.jpg
    ├── app_3/             # Arcade Games (WORKING but incomplete)
    │   ├── app_3.py
    │   ├── app_3.jpg
    │   ├── player.png, invader1.png, invader2.png
    │   ├── space_invaders.jpg, brick_breaker.jpg
    │   └── laser.mp3, bounce.mp3, explosion.mp3, game_start.mp3
    ├── app_4/             # Keyboard + Speech (BROKEN - needs RealtimeSTT)
    │   ├── app_4.py
    │   └── app_4.jpg
    ├── app_5/             # Grid Tool (WORKING)
    │   ├── app_5.py
    │   └── app_5.jpg
    ├── app_6/             # PCB Designer (WORKING)
    │   ├── app_6.py
    │   ├── app_6.jpg
    │   └── rescale_test.py
    ├── app_7/             # NOT IMPLEMENTED (placeholder only)
    │   └── app_7.jpg
    └── app_8/             # NOT IMPLEMENTED (placeholder only)
        └── app_8.jpg
```

---

## Key Files Deep Dive

### home_screen.py

**Purpose:** Main application launcher

**Key Components:**

1. **AppCircle class** (lines 28-93)
   - Manages individual app icons and the main home button
   - Handles animation states and positioning
   - Loads and displays app images
   - Properties: center, radius, is_main, visible, final_pos

2. **map_coords() function** (lines 95-98)
   ```python
   def map_coords(x, y):
       mapped_x = (y / 1080) * 1920
       mapped_y = 1080 - ((x / 1920) * 1080)
       return mapped_x, mapped_y
   ```
   - **CRITICAL:** This handles inverted/rotated touchscreen coordinates
   - Transforms raw touch input to display coordinates
   - May need adjustment for different hardware

3. **create_circles() function** (lines 100-117)
   - Creates 1 main circle + 8 app circles
   - Arranges apps in circular pattern (360° / 8 = 45° spacing)
   - Distance from center: 250px
   - Main circle radius: 100px
   - App circle radius: 50px

4. **run_home_screen() function** (lines 119-180)
   - Main event loop
   - Handles touch events with toggle delays
   - Manages app visibility animations
   - Dynamically imports and launches apps

**Important Variables:**
- `SCREEN_WIDTH`, `SCREEN_HEIGHT`: From .env file
- `HOME_TOGGLE_DELAY = 1.0`: Prevents accidental double-taps
- `APP_SELECT_DELAY = 1.0`: Prevents launching app during menu animation
- `LOGO_DELAY = 1`: Black screen duration before showing logo

**App Loading Mechanism:**
```python
app = f'app_{circle.app_index}.app_{circle.app_index}'
mod = __import__(f'apps.{app}', fromlist=[''])
mod.run(screen)  # Calls the app's run() function
```

### App Architecture Pattern

**Every app MUST follow this pattern:**

```python
import pygame
import sys
import os
from dotenv import load_dotenv

load_dotenv()

# Initialize Pygame
pygame.init()
mixer = pygame.mixer
mixer.init()

# Screen settings
SCREEN_WIDTH = int(os.getenv('SCREEN_WIDTH'))
SCREEN_HEIGHT = int(os.getenv('SCREEN_HEIGHT'))
SCREEN_SIZE = (SCREEN_WIDTH, SCREEN_HEIGHT)

# Colors (standardized)
BLACK = (0, 0, 0)
WHITE = (255, 255, 255)
LIGHT_BLUE = (173, 216, 230)
NAVY_BLUE = (20, 20, 40)

def map_coords(x, y):
    """Transform touch coordinates to display coordinates"""
    mapped_x = (y / 1080) * 1920
    mapped_y = 1080 - ((x / 1920) * 1080)
    return int(mapped_x), int(mapped_y)

def run(screen):
    """Main app function - called by home screen launcher"""
    running = True

    # Create home button
    home_button_center = (x, y)  # Position varies by app
    home_button_radius = 50  # or 100 for larger buttons

    while running:
        for event in pygame.event.get():
            if event.type == pygame.QUIT:
                pygame.quit()
                sys.exit()
            elif event.type == pygame.MOUSEBUTTONDOWN:
                x, y = map_coords(*event.pos)  # ALWAYS map coordinates!

                # Check home button click
                if distance_to_home_button <= home_button_radius:
                    running = False  # Return to home screen
                    play_sound('audio/back.wav')

                # Handle other interactions...

        # Drawing code
        screen.fill(BLACK)

        # Draw home button
        pygame.draw.circle(screen, NAVY_BLUE, home_button_center, home_button_radius)
        pygame.draw.circle(screen, LIGHT_BLUE, home_button_center, home_button_radius, 5)
        font = pygame.font.Font(None, 36)
        text_surface = font.render('Home', True, WHITE)
        text_rect = text_surface.get_rect(center=home_button_center)
        screen.blit(text_surface, text_rect)

        pygame.display.flip()
        pygame.time.delay(1)  # or 10, 50 depending on app needs

if __name__ == '__main__':
    screen = pygame.display.set_mode(SCREEN_SIZE)
    pygame.display.set_caption('App Name')
    run(screen)
```

---

## Development Conventions

### 1. Touch Input Handling

**ALWAYS use map_coords() for touch events:**

```python
# CORRECT
elif event.type == pygame.MOUSEBUTTONDOWN:
    x, y = map_coords(*event.pos)
    # Use mapped_x, mapped_y for collision detection

# WRONG - will not work on rotated touchscreen
elif event.type == pygame.MOUSEBUTTONDOWN:
    x, y = event.pos
```

**Exception:** App 4 keyboard currently does NOT use map_coords (known bug)

### 2. Color Scheme

Use these standardized colors:

```python
BLACK = (0, 0, 0)           # Background
WHITE = (255, 255, 255)     # Text, borders
LIGHT_BLUE = (173, 216, 230)  # Accents, borders
NAVY_BLUE = (20, 20, 40)    # Button fills
LIGHT_GRAY = (200, 200, 200)  # Grid lines
RED = (255, 0, 0)           # Special elements
BLUE = (0, 0, 255)          # Special elements
```

### 3. Audio Feedback

Play sounds for user feedback:

```python
def play_sound(file_path):
    mixer.music.load(file_path)
    mixer.music.play()

# Usage
play_sound('audio/quick_click.wav')  # General click
play_sound('audio/confirmation.wav')  # Success
play_sound('audio/reject.wav')       # Error
play_sound('audio/back.wav')         # Return/cancel
play_sound('audio/home.wav')         # Home button
```

**Available sounds:**
- `startup.wav` - Home screen init
- `home.wav` - Home button toggle
- `confirmation.wav` - Success
- `reject.wav` - Error/failure
- `back.wav` - Return/cancel
- `quick_click.wav` - Generic click
- `drawing.wav` - Drawing/scanning
- `recording_start.mp3` - Recording

### 4. Button Design Pattern

**Circular Home Button:**
```python
home_button_center = (x, y)
home_button_radius = 50  # or 100

# Draw
pygame.draw.circle(screen, NAVY_BLUE, home_button_center, home_button_radius)
pygame.draw.circle(screen, LIGHT_BLUE, home_button_center, home_button_radius, 5)
font = pygame.font.Font(None, 36)
text = font.render('Home', True, WHITE)
screen.blit(text, text.get_rect(center=home_button_center))

# Click detection
if math.hypot(x - home_button_center[0], y - home_button_center[1]) <= home_button_radius:
    running = False
```

**Rectangular Button:**
```python
button_rect = pygame.Rect(x, y, width, height)

# Draw
pygame.draw.rect(screen, NAVY_BLUE, button_rect, border_radius=15)
pygame.draw.rect(screen, LIGHT_BLUE, button_rect, 5, border_radius=15)
text = font.render('Label', True, WHITE)
screen.blit(text, text.get_rect(center=button_rect.center))

# Click detection
if button_rect.collidepoint(mapped_x, mapped_y):
    # Handle click
```

### 5. Screen Dimensions

**ALWAYS load from environment:**

```python
from dotenv import load_dotenv
import os

load_dotenv()
SCREEN_WIDTH = int(os.getenv('SCREEN_WIDTH'))
SCREEN_HEIGHT = int(os.getenv('SCREEN_HEIGHT'))
SCREEN_SIZE = (SCREEN_WIDTH, SCREEN_HEIGHT)
```

**Never hardcode screen dimensions!**

### 6. File Paths

All file paths are relative to project root:

```python
# Correct
image = pygame.image.load('./apps/app_1/app_1.jpg')
play_sound('audio/back.wav')

# Wrong (absolute paths)
image = pygame.image.load('/home/user/HoloMat2/apps/app_1/app_1.jpg')
```

### 7. App Naming Convention

- Folder: `apps/app_X/` where X is 1-8
- Main file: `apps/app_X/app_X.py`
- Icon image: `apps/app_X/app_X.jpg`
- Entry point: `def run(screen):`

### 8. Frame Rate Control

```python
pygame.time.delay(1)   # ~1000 FPS - fast UI interactions
pygame.time.delay(10)  # ~100 FPS - games
pygame.time.delay(50)  # ~20 FPS - home screen, slower apps
```

Choose appropriate delay based on app needs.

---

## Known Issues and Workarounds

### Issue 1: Missing .env File

**Problem:** All apps crash without .env file

**Solution:** Create `.env` in project root:
```env
SCREEN_WIDTH=1920
SCREEN_HEIGHT=1080
```

### Issue 2: App 2 camera_manager Missing

**Problem:** app_2.py expects `camera_manager` parameter

**Current Code:**
```python
def run(screen, camera_manager):  # camera_manager doesn't exist!
```

**Workaround Options:**
1. Create separate camera_manager.py module
2. Make App 2 initialize its own camera
3. Disable App 2 until fixed

**Proper Fix:** Create camera_manager.py:
```python
import cv2
import mediapipe as mp
import numpy as np

class CameraManager:
    def __init__(self, camera_index=0):
        self.cap = cv2.VideoCapture(camera_index)
        self.hands = mp.solutions.hands.Hands()
        # Set up perspective transformation matrix (M)
        # Implementation needed

    def update(self):
        # Read frame, detect hands, return success
        pass

    def get_transformed_landmarks(self):
        # Return hand landmark positions
        pass
```

### Issue 3: Incomplete requirements.txt

**Problem:** Many dependencies missing

**Full requirements.txt should be:**
```
pygame==2.5.0
python-dotenv==1.0.0
opencv-python
torch
torchvision
transformers
pillow
mediapipe
RealtimeSTT
numpy
```

### Issue 4: App 4 Doesn't Use map_coords for Keyboard

**Problem:** Keyboard buttons use raw event.pos (line 110)

**Fix:** Change line 110 from:
```python
x, y = event.pos
```
To:
```python
x, y = map_coords(*event.pos)
```

### Issue 5: Missing Directories

**Problem:** Apps try to save to non-existent directories

**Fix:** Create these directories:
- `./scans/` (for App 2 depth maps)
- Any other export directories

Or add directory creation in app initialization:
```python
os.makedirs('./scans/', exist_ok=True)
```

---

## Adding a New App

### Step-by-Step Process

**1. Create app directory:**
```bash
mkdir apps/app_X
```

**2. Create app icon (256x256 recommended):**
- Save as `apps/app_X/app_X.jpg`

**3. Create app_X.py from template:**

```python
import pygame
import sys
import os
from dotenv import load_dotenv

load_dotenv()
pygame.init()
mixer = pygame.mixer
mixer.init()

SCREEN_WIDTH = int(os.getenv('SCREEN_WIDTH'))
SCREEN_HEIGHT = int(os.getenv('SCREEN_HEIGHT'))
SCREEN_SIZE = (SCREEN_WIDTH, SCREEN_HEIGHT)

BLACK = (0, 0, 0)
WHITE = (255, 255, 255)
LIGHT_BLUE = (173, 216, 230)
NAVY_BLUE = (20, 20, 40)

def map_coords(x, y):
    mapped_x = (y / 1080) * 1920
    mapped_y = 1080 - ((x / 1920) * 1080)
    return int(mapped_x), int(mapped_y)

def play_sound(file_path):
    mixer.music.load(file_path)
    mixer.music.play()

def run(screen):
    running = True
    home_button_center = (100, 100)
    home_button_radius = 50

    while running:
        for event in pygame.event.get():
            if event.type == pygame.QUIT:
                pygame.quit()
                sys.exit()
            elif event.type == pygame.MOUSEBUTTONDOWN:
                x, y = map_coords(*event.pos)

                # Home button check
                if ((x - home_button_center[0])**2 +
                    (y - home_button_center[1])**2 <= home_button_radius**2):
                    play_sound('audio/back.wav')
                    running = False

                # Your app logic here

        screen.fill(BLACK)

        # Your drawing code here

        # Draw home button
        pygame.draw.circle(screen, NAVY_BLUE, home_button_center, home_button_radius)
        pygame.draw.circle(screen, LIGHT_BLUE, home_button_center, home_button_radius, 5)
        font = pygame.font.Font(None, 36)
        text = font.render('Home', True, WHITE)
        screen.blit(text, text.get_rect(center=home_button_center))

        pygame.display.flip()
        pygame.time.delay(50)

if __name__ == '__main__':
    screen = pygame.display.set_mode(SCREEN_SIZE)
    pygame.display.set_caption('My App')
    run(screen)
```

**4. Test standalone:**
```bash
python apps/app_X/app_X.py
```

**5. Test from launcher:**
```bash
python home_screen.py
```

---

## Testing Guidelines

### Manual Testing Checklist

For each app, verify:

- [ ] Loads successfully from home screen
- [ ] Touch inputs use map_coords()
- [ ] Home button returns to launcher
- [ ] Audio feedback works
- [ ] No crashes on missing resources
- [ ] Proper cleanup on exit
- [ ] Consistent UI colors and style

### Common Issues to Check

1. **Coordinate mapping:** Test all clickable elements with mapped coordinates
2. **Resource loading:** Verify all images/sounds load correctly
3. **Exit handling:** Ensure app returns cleanly to home screen
4. **Performance:** Check for lag or high CPU usage
5. **Error messages:** Add try-catch for file operations

### Testing on Target Hardware

If testing on actual touchscreen device:

1. Verify touch calibration with App 5 (Grid Tool)
2. Test coordinate mapping accuracy
3. Check audio output levels
4. Verify screen dimensions in .env match hardware
5. Test all apps in sequence

---

## Code Style Preferences

### Naming Conventions

- **Variables:** snake_case (`home_button_center`, `selected_color`)
- **Functions:** snake_case (`map_coords()`, `play_sound()`)
- **Classes:** PascalCase (`AppCircle`, `KeyButton`, `CameraManager`)
- **Constants:** UPPER_SNAKE_CASE (`SCREEN_WIDTH`, `NAVY_BLUE`)

### Code Organization

```python
# 1. Imports
import pygame
import sys
...

# 2. Initialize Pygame
pygame.init()
mixer.init()

# 3. Constants
SCREEN_WIDTH = ...
COLORS = ...

# 4. Helper functions
def map_coords(x, y):
    ...

# 5. Classes (if any)
class MyClass:
    ...

# 6. Main function
def run(screen):
    ...

# 7. Entry point
if __name__ == '__main__':
    ...
```

### Comments

Use comments for:
- Non-obvious coordinate transformations
- Complex game logic
- Hardware-specific calibrations
- TODO items

```python
# Transform touch coordinates (hardware is rotated 90° and inverted)
mapped_x = (y / 1080) * 1920

# TODO: Add collision detection for enemies
```

---

## Debugging Tips

### Enable Debug Output

Add print statements for troubleshooting:

```python
print(f"Touch at: ({x}, {y}) -> Mapped: ({mapped_x}, {mapped_y})")
print(f"Button clicked: {button.label}")
```

### Common Debug Scenarios

**Touch not registering:**
```python
# Add visual feedback
elif event.type == pygame.MOUSEBUTTONDOWN:
    x, y = map_coords(*event.pos)
    print(f"Touch: {x}, {y}")  # Debug print
    pygame.draw.circle(screen, (255, 0, 0), (x, y), 20)  # Visual marker
```

**App not loading:**
```python
# In home_screen.py, add try-except around app loading
try:
    app = f'app_{circle.app_index}.app_{circle.app_index}'
    mod = __import__(f'apps.{app}', fromlist=[''])
    mod.run(screen)
except Exception as e:
    print(f"Error loading app {circle.app_index}: {e}")
    import traceback
    traceback.print_exc()
```

**Resource not found:**
```python
# Check file exists before loading
import os
if os.path.exists(image_path):
    image = pygame.image.load(image_path)
else:
    print(f"Warning: Image not found: {image_path}")
    image = None  # Use fallback
```

---

## Performance Optimization

### Image Loading

Cache images instead of loading every frame:

```python
# BAD - loads every frame
screen.blit(pygame.image.load('image.jpg'), (0, 0))

# GOOD - load once
if not hasattr(self, 'cached_image'):
    self.cached_image = pygame.image.load('image.jpg')
screen.blit(self.cached_image, (0, 0))
```

### Sound Loading

Sounds are reloaded each time with mixer.music.load(), which is acceptable for occasional clicks. For frequent sounds, consider pygame.mixer.Sound():

```python
# For frequently played sounds
click_sound = pygame.mixer.Sound('audio/quick_click.wav')
click_sound.play()
```

### Frame Rate

Adjust delay based on app needs:

```python
# High-performance game
pygame.time.delay(10)  # ~100 FPS

# Standard UI
pygame.time.delay(50)  # ~20 FPS

# Low-priority background app
pygame.time.delay(100)  # ~10 FPS
```

---

## Dependency Management

### Core Dependencies (Required)

```python
pygame==2.5.0         # Graphics and UI
python-dotenv==1.0.0  # Environment variables
```

### Optional Dependencies (App-specific)

```python
# App 2 only
opencv-python         # Camera capture
torch                 # ML inference
transformers          # Depth estimation model
pillow               # Image processing
mediapipe            # Hand tracking
numpy                # Array operations

# App 4 only
RealtimeSTT          # Speech-to-text
```

### Installing Dependencies

```bash
# Minimal (home screen + apps 1, 3, 5, 6)
pip install pygame python-dotenv

# Full (all apps)
pip install -r requirements.txt
```

### Handling Missing Dependencies

Apps should gracefully degrade:

```python
try:
    from RealtimeSTT import AudioToTextRecorder
    HAS_STT = True
except ImportError:
    HAS_STT = False
    print("Warning: RealtimeSTT not installed, speech input disabled")

# Later in code
if HAS_STT:
    # Use speech features
else:
    # Disable speech button or show error message
```

---

## Architecture Decisions

### Why Pygame?

- Simple 2D graphics
- Good touch input support
- Cross-platform
- Low overhead
- Easy to prototype

### Why Modular App Structure?

- Each app is independent
- Easy to add/remove apps
- Isolated app failures
- Clear separation of concerns
- Simpler testing

### Why Custom Touch Mapping?

- Hardware touchscreen is rotated/inverted
- Allows using standard pygame event handling
- Single mapping function (map_coords) used everywhere
- Easy to adjust for different hardware

### Why Audio Feedback?

- Touchscreens lack tactile feedback
- Helps user know input was registered
- Improves UX on large displays
- Sounds are lightweight (<100KB each)

---

## Future Enhancements

### Potential Features

1. **Multi-page launcher** - Support more than 8 apps
2. **App settings** - Per-app preferences/config
3. **Screen rotation** - Support multiple orientations
4. **Gesture support** - Swipe, pinch, multi-touch
5. **App preview** - Show app screenshot before launch
6. **Recent apps** - Quick access to last used apps
7. **Search functionality** - Find apps by name
8. **Theme system** - Customizable colors/styles
9. **Widget support** - Show info without launching app
10. **Power management** - Screen dimming, sleep mode

### Suggested New Apps (app_7, app_8)

**App 7 Ideas:**
- Calculator (scientific or basic)
- Drawing/Paint app
- Note-taking app
- File browser
- Music player
- Weather display
- Clock/Timer/Stopwatch
- Settings/Preferences

**App 8 Ideas:**
- Photo viewer/gallery
- PDF reader
- System monitor (CPU, RAM, temp)
- Network tools (ping, speed test)
- Calendar/Schedule
- Code editor
- Terminal emulator
- Camera viewer (without depth estimation)

---

## Troubleshooting Guide

### App Won't Launch from Home Screen

**Symptoms:** Clicking app icon does nothing or plays reject sound

**Possible causes:**
1. App file doesn't exist
2. Syntax error in app code
3. Missing dependency
4. Wrong folder structure

**Debug steps:**
```bash
# Check app file exists
ls apps/app_X/app_X.py

# Test app standalone
python apps/app_X/app_X.py

# Check for syntax errors
python -m py_compile apps/app_X/app_X.py
```

### Touch Input Not Working

**Symptoms:** Clicks don't register or register in wrong location

**Possible causes:**
1. Not using map_coords()
2. Wrong screen dimensions in .env
3. Touch calibration incorrect

**Debug steps:**
```python
# Add to app to visualize touches
elif event.type == pygame.MOUSEBUTTONDOWN:
    raw_x, raw_y = event.pos
    mapped_x, mapped_y = map_coords(raw_x, raw_y)
    print(f"Raw: ({raw_x}, {raw_y}) -> Mapped: ({mapped_x}, {mapped_y})")
    pygame.draw.circle(screen, (255, 0, 0), (mapped_x, mapped_y), 30)
```

### Audio Not Playing

**Symptoms:** No sound on button clicks

**Possible causes:**
1. Audio files missing
2. Wrong file path
3. Pygame mixer not initialized
4. Audio hardware issue

**Debug steps:**
```python
def play_sound(file_path):
    try:
        if os.path.exists(file_path):
            mixer.music.load(file_path)
            mixer.music.play()
            print(f"Playing: {file_path}")
        else:
            print(f"Audio file not found: {file_path}")
    except Exception as e:
        print(f"Audio error: {e}")
```

### App 2 (Depth Scanner) Won't Run

**Known Issue:** Requires camera_manager module that doesn't exist

**Fix:**
1. Create camera_manager.py (see Issue 2 above)
2. Or modify app_2.py to initialize its own camera
3. Or comment out App 2 icon in home screen

### Performance Issues

**Symptoms:** Lag, slow response, high CPU usage

**Possible causes:**
1. Too many image loads per frame
2. Too fast frame rate (delay too low)
3. Heavy ML model loading (App 2)
4. No delay in main loop

**Optimizations:**
```python
# Cache images
self.image = pygame.image.load('image.jpg')  # Load once in __init__

# Appropriate delay
pygame.time.delay(50)  # Not 1 unless needed

# Lazy load heavy resources
if not self.model_loaded:
    self.model = load_heavy_model()
    self.model_loaded = True
```

---

## Quick Reference

### Essential Patterns

**App entry point:**
```python
def run(screen):
    running = True
    while running:
        # Event handling
        # Drawing
        pygame.display.flip()
```

**Touch handling:**
```python
elif event.type == pygame.MOUSEBUTTONDOWN:
    x, y = map_coords(*event.pos)
```

**Home button:**
```python
if math.hypot(x - cx, y - cy) <= radius:
    running = False
```

**Audio feedback:**
```python
mixer.music.load('audio/quick_click.wav')
mixer.music.play()
```

### File Locations

| Purpose | Path |
|---------|------|
| Main launcher | `home_screen.py` |
| App code | `apps/app_X/app_X.py` |
| App icon | `apps/app_X/app_X.jpg` |
| Sound effects | `audio/*.wav` |
| Config | `.env` |
| Dependencies | `requirements.txt` |

### Color Reference

```python
BLACK = (0, 0, 0)
WHITE = (255, 255, 255)
LIGHT_BLUE = (173, 216, 230)  # #ADD8E6
NAVY_BLUE = (20, 20, 40)      # #141428
LIGHT_GRAY = (200, 200, 200)
RED = (255, 0, 0)
BLUE = (0, 0, 255)
```

### Coordinate Systems

```
Display: (0,0) at top-left, (1920,1080) at bottom-right
Touch (raw): Rotated/inverted - use map_coords()
Touch (mapped): Matches display coordinates
```

---

## AI Assistant Workflow

When helping a developer with HoloMat2:

1. **Read UPDATES.md first** for current project status
2. **Check which app** they're working on
3. **Verify dependencies** are in requirements.txt
4. **Follow the app template pattern** (see "App Architecture Pattern")
5. **Always use map_coords()** for touch input
6. **Match the existing color scheme** (NAVY_BLUE, LIGHT_BLUE)
7. **Include home button** in every app
8. **Add audio feedback** for interactions
9. **Test standalone first** before testing from launcher
10. **Document any new conventions** in this file

### Common Tasks

**"Add a new app"**
→ Use template from "Adding a New App" section

**"Fix touch input"**
→ Check map_coords() usage, verify .env dimensions

**"Add a feature to existing app"**
→ Review app code first, maintain consistency with existing patterns

**"Debug why app won't launch"**
→ Follow "Troubleshooting Guide" section

**"Optimize performance"**
→ Check "Performance Optimization" section

---

## Contact and Support

For issues or questions:

1. Check UPDATES.md for known issues
2. Review this file (CLAUDE.md) for conventions
3. Read README.md for user-facing documentation
4. Test apps standalone before reporting launcher issues

---

## Version History

**v1.0 (2025-11-16)**
- Initial documentation
- Complete codebase analysis
- Architecture patterns documented
- Known issues cataloged
- Development conventions established

---

## Appendix: Complete App Summary

| App | Name | Status | Dependencies | Line Count | Features |
|-----|------|--------|--------------|------------|----------|
| 1 | Measurement Tool | ✅ Working | pygame, dotenv | 121 | Line drawing, distance measurement, clear function |
| 2 | Depth Scanner | ❌ Broken | +opencv, torch, transformers, mediapipe | 188 | Camera, AI depth estimation, hand tracking |
| 3 | Arcade Games | ⚠️ Partial | pygame, dotenv | 201 | Space Invaders, Brick Breaker (basic) |
| 4 | Keyboard + Speech | ❌ Broken | +RealtimeSTT | 160 | On-screen keyboard, speech-to-text |
| 5 | Grid Tool | ✅ Working | pygame, dotenv | 193 | Adjustable grid, slider, presets |
| 6 | PCB Designer | ✅ Working | pygame, dotenv | 239 | Traces, holes, colors, undo, export |
| 7 | TBD | ❌ Not implemented | - | 0 | Placeholder only |
| 8 | TBD | ❌ Not implemented | - | 0 | Placeholder only |

**Total lines of app code:** 1,102 (excluding placeholders)
**Total lines including home_screen.py:** 1,288

---

*This document is maintained for AI assistants. Keep it updated when making significant architectural changes or adding new conventions.*
