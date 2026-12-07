# Hacker Blink

A blink-controlled Hacker News reader inspired by [Blinkipedia](https://blinkipedia.pankajtanwar.in/). Navigate through HN stories by blinking — your camera feed never leaves your browser.

**[Live Demo →](#)** (replace with your deployed URL)

## Features

- **Blink Detection**: Uses MediaPipe Face Landmarker to detect eye blinks in real-time
- **Privacy First**: All video processing happens in your browser using WebAssembly. No video or images are uploaded anywhere
- **Multiple Feeds**: Switch between top, new, and best stories
- **History Navigation**: Wink your left eye to go back to previous stories
- **Keyboard Controls**: Works without a camera using keyboard shortcuts
- **Debug Mode**: Visual feedback showing eye landmarks and blink detection scores

## How It Works

### Blink Detection

The page uses Google's [MediaPipe Face Landmarker](https://developers.google.com/mediapipe/solutions/vision/face_landmarker) to:
1. Detect face landmarks (468 points including detailed eye regions)
2. Calculate Eye Aspect Ratio (EAR) for each eye
3. Detect when both eyes close simultaneously (blink) or just the left eye closes (wink)

**Eye Aspect Ratio**: The ratio of vertical to horizontal eye distances. When you blink, this ratio drops significantly.

### Story Loading

Stories are fetched from the official [Hacker News Firebase API](https://github.com/HackerNews/API):
- `https://hacker-news.firebaseio.com/v0/topstories.json` - top stories
- `https://hacker-news.firebaseio.com/v0/newstories.json` - newest stories  
- `https://hacker-news.firebaseio.com/v0/beststories.json` - best stories
- `https://hacker-news.firebaseio.com/v0/item/{id}.json` - individual story details

The page prefetches upcoming stories for instant navigation.

## Controls

### 👁️ Eye Gestures (requires camera)
- **Blink both eyes** → Next story
- **Left eye wink** → Previous story
- **Right eye wink** → Open article in new tab
- **Long blink (~1s)** → Open HN comments

### ⌨️ Keyboard Shortcuts
- **Space / →** → Next story
- **← / Backspace** → Previous story
- **Enter / O** → Open article
- **C** → Open HN comments
- **T / N / B** → Switch to Top/New/Best feed
- **D** → Toggle debug view
- **?** → Show controls legend

### 📱 Touch & Mouse
- **Swipe left** → Next story
- **Swipe right** → Previous story
- **On-screen buttons** → All navigation actions

### ⚠️ Popup Blocker Note
When you trigger window.open via eye gestures (winks, long blinks), popup blockers may prevent the new tab from opening. If this happens, the page will show a confirmation prompt that opens the link in the same tab when you click "Open". This is a browser security feature and can't be bypassed without an actual click event.

## Technical Details

### Dependencies (via CDN)

- MediaPipe Tasks Vision v0.10.14 (Face Landmarker model)
- Loaded from jsDelivr CDN with SRI-eligible pinned versions

### Browser Compatibility

Tested and works on:
- Chrome/Edge (desktop)
- Firefox (desktop)
- Safari (desktop)

Mobile browsers may work but camera permissions and processing can be inconsistent.

### Privacy & Security

- **No backend**: This is a static HTML file with no server component
- **No tracking**: No analytics, no cookies, no external requests except for HN API and MediaPipe CDN
- **Local processing**: Face detection runs entirely in your browser via WebAssembly
- **No storage**: No data is saved to disk or localStorage
- **Camera permissions**: The page will ask for camera access, but works fine without it using keyboard controls

## Running Locally

Just open `index.html` in a modern web browser. That's it!

```bash
# Option 1: Direct open
open index.html

# Option 2: Local server (recommended for HTTPS)
python3 -m http.server 8000
# Visit http://localhost:8000
```

**Note**: Some browsers require HTTPS for camera access (except on localhost).

## Deploying to Static Hosting

This is a pure static site — just upload `index.html` and `favicon.svg` to any static host.

### GitHub Pages (Free)

1. Push this repo to GitHub
2. Go to **Settings** → **Pages**
3. Set **Source** to **Deploy from a branch**
4. Select **main** branch, **/ (root)** folder
5. Click **Save**
6. Your site will be live at `https://yourusername.github.io/hacker-blink/`

```bash
# Quick setup
git add .
git commit -m "Initial commit"
git remote add origin git@github.com:yourusername/hacker-blink.git
git push -u origin main
```

### Cloudflare Pages (Free)

1. Push to GitHub/GitLab
2. Go to [Cloudflare Pages](https://pages.cloudflare.com/)
3. Click **Create a project** → **Connect to Git**
4. Select your repo
5. Leave **Build settings** empty (no build needed)
6. Click **Save and Deploy**
7. Live in ~1 minute at `https://hacker-blink.pages.dev`

### Netlify (Free)

**Option 1: Drag & Drop**
1. Go to [Netlify Drop](https://app.netlify.com/drop)
2. Drag the folder containing `index.html` and `favicon.svg`
3. Done! Live in seconds.

**Option 2: Git Deploy**
1. Push to GitHub
2. Go to [Netlify](https://app.netlify.com/)
3. Click **Add new site** → **Import an existing project**
4. Connect to Git, select repo
5. Leave build settings empty
6. Click **Deploy**

### Vercel (Free)

```bash
# Install Vercel CLI
npm i -g vercel

# Deploy from this directory
vercel

# Follow prompts, done!
```

### After Deployment

1. Update the Open Graph image URLs in `index.html` (lines ~12-13) with your actual domain
2. Update the **[Live Demo →]** link in this README
3. Consider adding a custom domain (all platforms above support this free)

## How to Use

1. Open the page in your browser
2. Grant camera permission when prompted (optional)
3. Wait for "Camera ready. Blink to start!"
4. Start reading stories by blinking!

**If camera doesn't work**: Just use the space bar to navigate. The experience is the same.

## Customization

The code is intentionally kept as a single HTML file with inline CSS and JavaScript for readability and portability. You can easily customize:

- **Blink sensitivity**: Adjust `EYE_AR_THRESH` (default 0.21) in the JavaScript
- **Cooldown period**: Change `BLINK_COOLDOWN` (default 400ms)
- **Story count**: Modify the initial batch size and prefetch logic
- **Styling**: Edit the inline CSS

## Mobile Support

Hacker Blink is **mobile-first** and works great on phones:
- ✅ iOS Safari (requires HTTPS for camera)
- ✅ Android Chrome (requires HTTPS for camera)
- ✅ Front-facing camera with auto-calibration
- ✅ Touch-optimized UI with large tap targets
- ✅ Swipe navigation (left/right)
- ✅ GPU acceleration with CPU fallback for smooth performance
- ✅ Responsive layout that adapts to any screen size

**Note**: Camera access requires HTTPS. Test from your hosted URL, not from `file://` or `http://localhost` on mobile.

## Stats & Features

- **Session blink counter**: See how many times you've blinked
- **Stories read**: Track your reading progress
- **Stories per minute**: Real-time reading speed
- **Auto-calibration**: Adapts to glasses, lighting, and your eyes
- **Sensitivity controls**: Fine-tune detection in debug view (press D)
- **False positive prevention**: Smart thresholds and frame counting

## Credits

- Inspired by [Blinkipedia](https://blinkipedia.pankajtanwar.in/) by Pankaj Tanwar
- Face detection powered by [Google MediaPipe](https://developers.google.com/mediapipe)
- Stories from [Hacker News API](https://github.com/HackerNews/API)

## License

MIT License - feel free to use, modify, and share!
