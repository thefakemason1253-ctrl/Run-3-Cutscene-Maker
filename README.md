# Run-3-Cutscene-Maker
Original by player_o3

A web-based cutscene editor for Run 3, featuring character animation, camera control, dialogue, and keyframe timeline management.

## Features

- **Character Selection** - Choose between Runner, Skater, Lizard, and Bunny
- **Animation Timeline** - Create keyframes and interpolate animations across 200 frames
- **Camera Controls** - Rotate and pan the camera perspective
- **Dialogue System** - Add speech bubbles to your cutscenes
- **Real-time Preview** - Watch your animation play in real-time
- **Export/Import** - Save and load cutscenes as JSON files

## Getting Started

### Usage

1. **Open the Application** - Load the HTML file in your web browser
2. **Select a Character** - Use the "Active Character" dropdown to choose which character to animate
3. **Adjust Properties**:
   - **Character X Pos**: Move the character left/right (100-700)
   - **Character Scale**: Make the character bigger/smaller (5-30)
   - **Camera Rotation**: Tilt the camera view (-180° to 180°)
   - **Dialogue Text**: Add speech bubble text

### Creating Keyframes

1. Adjust all settings to create your desired frame
2. Click **"Save Keyframe"** to lock in the current settings at the current frame
3. Move the timeline slider or use the frame counter
4. Repeat for additional keyframes

### Playback

- Click the **"Play"** button to preview your animation
- Use the **timeline slider** to scrub through frames manually
- The **frame counter** shows your current position (Frame: X / 200)

### Exporting & Importing

- **Export JSON** - Save your cutscene to a `.json` file for backup or sharing
- **Import JSON** - Load a previously saved cutscene

## Animation System

The editor uses linear interpolation to smoothly animate between keyframes:

```javascript
// Example keyframe structure
timelineData[0] = { 
  char: 'Runner',      // Character name
  x: 250,              // X position
  scale: 12,           // Character scale
  rot: -15,            // Camera rotation
  text: "Where am I going?"  // Dialogue text
};
```

## Default Keyframes

The editor comes with 3 example keyframes:
- **Frame 0**: Runner asking "Where am I going?"
- **Frame 60**: Runner wondering about the tunnel
- **Frame 120**: Skater warning "Watch out!"

## Keyboard & Mouse Controls

- **Timeline Slider**: Drag to navigate through frames
- **Play Button**: Toggle animation playback
- **File Input**: Use Import JSON to load saved cutscenes

## Browser Requirements

- Modern web browser with HTML5 Canvas support
- JavaScript enabled
- File access for import/export functionality

## File Structure

```
Run-3-Cutscene-Maker/
├── README.md           # This file
└── index.html          # Main application (HTML + CSS + JavaScript)
```

## Tips & Tricks

- Use smooth camera rotation combined with character movement for dynamic shots
- Layer multiple characters by setting different X positions
- Adjust character scale gradually for zoom effects
- Export often to prevent losing work

## License

Original concept by player_o3

## Support

For issues or questions about the cutscene maker, please create an issue in this repository.
