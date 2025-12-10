# Architecture

Screenity is a Chrome extension built with React and TypeScript that provides screen recording, annotation, and editing capabilities. This document explains the technical architecture to help contributors understand how the system works.

## Technology Stack

- **Chrome Extension**: Manifest V3
- **Frontend**: React 18 with TypeScript
- **Build Tool**: Webpack 5
- **Styling**: Sass/CSS
- **Video Processing**: MediaRecorder API, WebCodecs
- **AI Features**: TensorFlow.js, MediaPipe (background removal, segmentation)
- **Canvas Manipulation**: Fabric.js
- **State Management**: Chrome Storage API, LocalForage

## Extension Architecture

Screenity follows the Chrome Extension Manifest V3 architecture with three main layers:

### 1. Background Service Worker

**File**: `src/pages/Background/index.js`

The background script runs persistently and acts as the central coordinator:

- Manages global recording state (isRecording, isPaused, startTime)
- Handles keyboard shortcuts (Alt+Shift+G to start, Alt+Shift+X to cancel, Alt+Shift+M to pause)
- Routes messages between different components
- Manages Google Drive OAuth authentication
- Opens setup page on first install

### 2. Content Scripts

**File**: `src/pages/Content/index.jsx`

Injected into all web pages (`<all_urls>`) to provide in-page functionality:

- Renders the recording toolbar overlay
- Handles drawing and annotation layers on web pages
- Communicates with background script via message passing
- Manages user interactions during recording

### 3. Extension Pages

17 separate HTML pages, each with its own React application:

| Page | Purpose |
|------|---------|
| `recorder.html` | Main recording interface and controls |
| `recorderoffscreen.html` | Offscreen document for MediaRecorder API |
| `editor.html` | Video editor (runs in sandbox) |
| `editorwebcodecs.html` | WebCodecs-based video processing |
| `editorviewer.html` | Video playback and preview |
| `camera.html` | Camera feed management |
| `region.html` | Screen region selection UI |
| `permissions.html` | Permission request flows |
| `setup.html` | First-run setup wizard |
| `download.html` | Download progress and completion |
| `waveform.html` | Audio waveform visualization |
| `sandbox.html` | Sandboxed execution environment |
| `cloudrecorder.html` | Cloud recording features |
| `playground.html` | Development/testing interface |
| `backup.html` | Backup and restore functionality |

Each page is a standalone React application bundled separately by Webpack.

## Message Passing System

Components communicate using Chrome's message passing API with a typed message system.

### Message Types

Defined in `src/messaging/types.ts`:

```typescript
export type MessageType =
  | "start-recording"
  | "stop-recording"
  | "pause-recording"
  | "get-recording-state"
  | "open-editor"
  | "capture-tab"
  | "toggle-drawing"
  // ... and more
```

### Message Flow

```typescript
// From any component to background
sendToBackground({ type: "start-recording", payload: options })

// From background to specific tab
sendToTab(tabId, { type: "show-toolbar", payload: config })

// From background to all tabs
sendToAllTabs({ type: "stop-recording" })
```

### Message Handlers

Each component registers message listeners:

```javascript
onMessage((message, sender, sendResponse) => {
  switch (message.type) {
    case "start-recording":
      handleStartRecording(message.payload);
      sendResponse({ success: true });
      break;
    // ... handle other message types
  }
});
```

## Build Process

Webpack bundles each page component separately to optimize loading:

### Entry Points

```javascript
const entryPoints = {
  background: "src/pages/Background/index.js",
  contentScript: "src/pages/Content/index.jsx",
  recorder: "src/pages/Recorder/index.jsx",
  editor: "src/pages/Editor/index.jsx",
  // ... 13 more entry points
};
```

### Output Structure

```
build/
├── background.bundle.js       # Service worker
├── contentScript.bundle.js    # Content script
├── recorder.bundle.js         # Recorder page
├── recorder.html
├── editor.bundle.js           # Editor page
├── editor.html
├── manifest.json
├── assets/                    # Images, fonts, icons
└── _locales/                  # Internationalization
```

### Build Commands

```bash
npm run build      # Production build
npm start          # Development with hot reload
npm run watch      # Development with file watching
```

## Recording Flow

Understanding how recording works across components:

1. **User initiates recording** (toolbar click or keyboard shortcut)
2. **Background script** receives `start-recording` message
3. **Background** updates recording state and requests permissions
4. **Recorder page** opens and captures screen/tab via `chrome.tabCapture`
5. **Offscreen document** (`recorderoffscreen.html`) handles MediaRecorder
6. **Content script** shows toolbar overlay on the recorded tab
7. **User stops recording** via toolbar or keyboard shortcut
8. **Offscreen document** finalizes video blob
9. **Download page** handles saving or uploading to Google Drive
10. **Editor page** opens if user chooses to edit

## Key Directories

```
src/
├── pages/              # Extension pages (17 components)
│   ├── Background/     # Service worker
│   ├── Content/        # Content script
│   ├── Recorder/       # Recording interface
│   ├── Editor/         # Video editor
│   └── ...
├── messaging/          # Message passing utilities
│   ├── index.ts        # sendToBackground, sendToTab, onMessage
│   └── types.ts        # Message type definitions
├── assets/             # Static assets (images, fonts)
├── _locales/           # i18n translations
├── manifest.json       # Extension manifest
└── schema.json         # Managed storage schema
```

## Offscreen Documents

Chrome MV3 requires offscreen documents for certain APIs. Screenity uses `recorderoffscreen.html` for:

- MediaRecorder API (not available in service workers)
- Audio processing and mixing
- Canvas-based video manipulation

The background script creates/closes offscreen documents as needed:

```javascript
// Create offscreen document
chrome.offscreen.createDocument({
  url: 'recorderoffscreen.html',
  reasons: ['USER_MEDIA'],
  justification: 'Recording screen and audio'
});

// Close when done
chrome.offscreen.closeDocument();
```

## Sandbox Environment

The editor runs in a sandboxed environment for security:

```json
"sandbox": {
  "pages": ["editor.html"]
}
```

This isolates the editor from extension privileges while allowing:
- Video processing with WebCodecs
- Canvas manipulation with Fabric.js
- Audio editing with WaveSurfer.js

Communication with the sandbox happens via `postMessage`.

## Permissions Model

Screenity uses a progressive permissions model:

**Required permissions** (granted at install):
- `storage`, `tabs`, `activeTab`, `scripting`

**Optional permissions** (requested when needed):
- `desktopCapture` - for desktop recording
- `offscreen` - for offscreen documents
- `alarms` - for recording time limits
- `clipboardWrite` - for copying video links

**Host permissions**:
- `<all_urls>` - for content script injection and tab capture

## Development Workflow

1. **Clone and install**: `npm install`
2. **Start dev server**: `npm start` (enables hot reload)
3. **Load extension**: Chrome → Extensions → Load unpacked → `build/` folder
4. **Make changes**: Edit files in `src/`
5. **Rebuild**: Changes auto-rebuild in dev mode
6. **Test**: Reload extension in Chrome
7. **Build for production**: `npm run build`

## Adding New Components

To add a new page component:

1. Create folder in `src/pages/NewComponent/`
2. Add `index.jsx` (React component) and `index.html` (HTML template)
3. Add entry point to `webpack.config.js`:
   ```javascript
   newComponent: path.join(__dirname, "src", "pages", "NewComponent", "index.jsx")
   ```
4. Add to `web_accessible_resources` in `manifest.json` if needed
5. Rebuild: `npm run build`

## Contributing Guidelines

When working on the codebase:

- **Follow existing patterns**: Match the structure of similar components
- **Use the messaging system**: Don't create direct dependencies between components
- **Test across components**: Changes to messaging affect multiple parts
- **Check manifest permissions**: New features may require additional permissions
- **Update this document**: Add architectural changes to keep it current
