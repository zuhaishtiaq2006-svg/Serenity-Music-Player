# Serenity Music Player

A premium, feature-rich music player web application designed for an immersive listening experience. Serenity combines elegant glassmorphism design with powerful functionality, including persistent storage, dynamic playlists, and responsive controls—all running entirely in the browser.

## Overview

Serenity Music Player is a frontend-only application that enables users to upload, organize, and play their music collection with a polished interface. All data is stored locally using IndexedDB, ensuring songs and settings persist across sessions without requiring a backend server.

## Features

- IndexedDB Storage: Persistent storage for songs, settings, and cover art using the browser's IndexedDB API
- Playlist Management: Add, delete, search, and filter songs by genre or keyword
- Audio Controls: Play, pause, skip, volume adjustment, progress seeking, and time display
- Shuffle and Repeat: Toggle random playback or repeat current track
- Theme Toggle: Switch between dark and light themes with persistent preference
- Fullscreen Mode: Expand the player for an immersive experience
- Cover Art Upload: Add custom album artwork to individual songs
- Auto Duration Detection: Automatically extracts and displays song duration on upload
- Keyboard Shortcuts: Space (play/pause), arrow keys (navigation/volume), Delete (remove song)
- Animated Background: Subtle particle effects and gradient animations for visual appeal
- Responsive Design: Optimized layout for desktop, tablet, and mobile devices
- Glassmorphism UI: Modern translucent design with backdrop blur effects

## Tech Stack

- Frontend: HTML5, CSS3, Vanilla JavaScript (ES6+)
- Storage: IndexedDB for persistent song and settings data
- Audio: Web Audio API via HTML5 Audio element
- Fonts: Google Fonts (Inter)
- Icons: Font Awesome
- No build tools, frameworks, or external dependencies required

## Project Structure

- index.html: Single-file application containing all structure, styles, and scripts
- All CSS is embedded within the HTML file for portability
- All JavaScript logic is embedded for single-file deployment
- No external asset dependencies beyond CDN-loaded fonts and icons

## Installation

1. Clone or download the repository to your local machine
2. Open the index.html file in any modern web browser
3. No server setup, build process, or package installation is required

## Usage

### Adding Songs
1. Click the "Add Songs" button in the playlist section
2. Select one or more audio files from your device
3. Enter the artist name when prompted
4. Optionally add cover art when prompted for single-file uploads
5. Songs are automatically saved to IndexedDB and appear in your playlist

### Playback Controls
- Play/Pause: Click the central play button or press Space
- Previous/Next: Use the skip buttons or Left/Right arrow keys
- Progress Seeking: Click or drag anywhere on the progress bar
- Volume: Adjust using the slider or Up/Down arrow keys

### Playlist Management
- Search: Type in the search bar to filter songs by title or artist
- Filter by Genre: Click category buttons to show songs of a specific genre
- Delete Song: Hover over a song and click the trash icon, or press Delete when a song is selected
- Change Cover Art: Hover over the album artwork and click the image icon

### Settings
- Theme Toggle: Click the moon/sun icon in the header to switch themes
- Shuffle: Enable random playback order
- Repeat: Loop the current track
- Fullscreen: Expand the player to fill the screen
- Clear Data: Remove all saved songs and reset settings (use with caution)

## Data Persistence

All user data is stored locally using IndexedDB:
- Songs: Audio files (as Base64), metadata, and cover art are saved in the "songs" object store
- Settings: Volume, theme preference, shuffle/repeat state, and current song index are saved in the "settings" object store
- Data persists across browser sessions but remains specific to the device and browser used

## Browser Compatibility

- Google Chrome 80+
- Mozilla Firefox 75+
- Microsoft Edge 80+
- Safari 14+ (with IndexedDB support)

Note: Large audio files may impact performance due to Base64 encoding and local storage limits.

## Customization

To modify the visual design:
1. Locate the CSS variables in the :root and [data-theme="light"] sections
2. Adjust color values for backgrounds, text, accents, and glass effects
3. Modify animation durations or particle counts in the background animation sections
4. Save and refresh to apply changes

## Keyboard Shortcuts

| Key | Action |
|-----|--------|
| Space | Play/Pause |
| Left Arrow | Previous song |
| Right Arrow | Next song |
| Up Arrow | Increase volume |
| Down Arrow | Decrease volume |
| F | Toggle fullscreen |
| Delete | Delete current song |

## License

This project is open source and available for educational and personal use.

## Author

Zuha Ishtiaq
BS Software Engineering Student
COMSATS University Islamabad – Sahiwal Campus

## Contact

- Email: zuhaishtiaq2006@gmail.com
- LinkedIn: linkedin.com/in/zuha-ishtiaq-a86466331
- GitHub: github.com/zuhaishtiaq2006-svg
