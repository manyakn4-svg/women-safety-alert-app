# Design Document

## Overview

The Women Safety Alert App is a single self-contained HTML file that bundles all CSS and JavaScript inline. It requires no build step, no backend server, and no installation — a user opens the file in any modern browser and all 11 safety features are immediately available.

The app is structured as a tabbed single-page application (SPA) rendered entirely in the browser. Persistent state (contacts, community reports, settings) lives in `localStorage`. Ephemeral state (recording blobs, live-location timers, shake/voice listeners) lives in JavaScript module-level variables. External dependencies are limited to Leaflet.js loaded from a CDN `<script>` tag.

### Design Goals

- Zero-dependency runtime (except Leaflet CDN for maps)
- Works over `file://` protocol — no CORS-sensitive fetch calls
- Graceful degradation when optional APIs (DeviceMotion, SpeechRecognition, MediaRecorder) are absent
- All features reachable within two taps from the home screen
- SOS button always visible regardless of active tab

---

## Architecture

The app follows a **module-per-feature** pattern inside a single `<script>` block. Each feature is an IIFE-style object with `init()`, and where applicable `start()` / `stop()` methods. A thin `App` controller bootstraps all modules and owns the tab-switching logic.

```
┌─────────────────────────────────────────────────────────┐
│                    index.html                           │
│  ┌──────────┐  ┌──────────────────────────────────────┐ │
│  │ <style>  │  │            <script>                  │ │
│  │  (CSS)   │  │                                      │ │
│  └──────────┘  │  App (controller)                    │ │
│                │   ├─ SOS          (Req 1, 4)         │ │
│                │   ├─ LiveLocation (Req 2)             │ │
│                │   ├─ Contacts     (Req 3)             │ │
│                │   ├─ FakeCall     (Req 5)             │ │
│                │   ├─ ShakeDetect  (Req 6)             │ │
│                │   ├─ VoiceAlert   (Req 7)             │ │
│                │   ├─ Recorder     (Req 8)             │ │
│                │   ├─ SafeZone     (Req 9, 11)         │ │
│                │   ├─ NearbyHelp   (Req 10)            │ │
│                │   └─ MapView      (shared)            │ │
│                │                                      │ │
│                │  Storage (localStorage wrapper)       │ │
│                └──────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────┘
```

### Tab Layout

| Tab | Modules active |
|-----|---------------|
| Home | SOS, LiveLocation, FakeCall, ShakeDetect, VoiceAlert, Recorder |
| Contacts | Contacts |
| Map | MapView, SafeZone, NearbyHelp |
| Community | SafeZone (report form + list) |
| Settings | ShakeDetect toggle, VoiceAlert toggle |

The SOS button is rendered in a fixed-position overlay so it remains visible on every tab.

### Dependency Graph

```
SOS ──────────────────► Contacts (reads contact list)
SOS ──────────────────► LiveLocation (reads last coords)
SOS ──────────────────► Recorder (auto-starts audio)
ShakeDetect ──────────► SOS.trigger()
VoiceAlert ───────────► SOS.trigger()
SafeZone ─────────────► MapView (adds layer)
NearbyHelp ───────────► MapView (adds layer)
LiveLocation ─────────► MapView (updates marker)
Community ────────────► SafeZone (adds report marker)
```

---

## Components and Interfaces

### App Controller

```js
App.init()          // bootstraps all modules, sets up tab routing
App.switchTab(id)   // shows/hides tab panels, updates nav state
```

### SOS Module

```js
SOS.trigger()       // main entry point — called by button, shake, voice
SOS.buildMessage(coords)  // returns { text, mapsUrl, smsLinks[] }
SOS.showSOSScreen(message) // renders the SOS result overlay
```

`SOS.trigger()` flow:
1. Request geolocation (timeout 8 s)
2. Call `Recorder.startAudio()` (silent fail if denied)
3. Call `SOS.buildMessage(coords)`
4. Open `tel:` URI for first contact
5. Render SMS links for all contacts
6. Show 112 fallback button

### LiveLocation Module

```js
LiveLocation.start(durationMs)  // begins watchPosition loop
LiveLocation.stop()             // clears watchId, notifies user
LiveLocation.getLastCoords()    // returns {lat, lng} | null
```

### Contacts Module

```js
Contacts.add(name, phone)       // validates, persists, re-renders list
Contacts.remove(id)             // removes from store, re-renders
Contacts.getAll()               // returns TrustedContact[]
Contacts.render()               // updates DOM list
```

### FakeCall Module

```js
FakeCall.configure(callerName)  // sets caller name in state
FakeCall.trigger()              // shows overlay, plays ringtone
FakeCall.answer()               // transitions to in-call screen, starts timer
FakeCall.end()                  // stops timer, dismisses overlay
```

### ShakeDetector Module

```js
ShakeDetector.enable()          // adds devicemotion listener
ShakeDetector.disable()         // removes listener
ShakeDetector.isSupported()     // returns bool
// Internal: tracks last 3 acceleration magnitudes within 1-second window
```

### VoiceAlert Module

```js
VoiceAlert.start()              // creates SpeechRecognition, begins listening
VoiceAlert.stop()               // aborts recognition
VoiceAlert.isSupported()        // returns bool
// Triggers SOS.trigger() when transcript contains "help me"
```

### Recorder Module

```js
Recorder.startAudio()           // getUserMedia({audio:true}), starts MediaRecorder
Recorder.startVideo()           // getUserMedia({audio:true, video:true})
Recorder.stop()                 // stops MediaRecorder, creates Blob URL, offers download
Recorder.isSupported()          // returns bool
// Max duration: 5 minutes (300 000 ms), enforced via setTimeout
```

### SafeZone Module

```js
SafeZone.init(map)              // adds layer group to map
SafeZone.load()                 // reads from localStorage + sample data, renders markers
SafeZone.addReport(report)      // persists + adds marker immediately
SafeZone.removeReport(id)       // removes from store + removes marker
SafeZone.toggle(visible)        // shows/hides layer
```

### NearbyHelp Module

```js
NearbyHelp.init(map)            // adds layer group to map
NearbyHelp.load(coords)         // renders sample police/hospital markers near coords
NearbyHelp.isWithinRadius(place, coords, radiusKm)  // haversine check
```

### MapView Module

```js
MapView.init(containerId)       // creates Leaflet map, returns map instance
MapView.setCenter(lat, lng)     // pans map
MapView.updateUserMarker(lat, lng) // moves user position marker
```

### Storage Module

```js
Storage.get(key)                // JSON.parse(localStorage.getItem(key)) ?? []
Storage.set(key, value)         // localStorage.setItem(key, JSON.stringify(value))
Storage.remove(key)             // localStorage.removeItem(key)
```

---

## Data Models

### TrustedContact

```js
{
  id: string,        // crypto.randomUUID() or Date.now().toString()
  name: string,      // display name
  phone: string      // E.164 or local format, used in tel:/sms: URIs
}
```

Stored in `localStorage` under key `"contacts"` as a JSON array.

### CommunityReport

```js
{
  id: string,
  description: string,
  lat: number,
  lng: number,
  timestamp: string  // ISO 8601
}
```

Stored in `localStorage` under key `"community_reports"` as a JSON array.

### AppSettings

```js
{
  shakeEnabled: boolean,   // default: true
  voiceEnabled: boolean,   // default: false
  fakeCallerName: string   // default: "Mom"
}
```

Stored in `localStorage` under key `"settings"` as a JSON object.

### SafeZoneSeedData (in-memory, not persisted)

```js
[
  { id: string, label: string, lat: number, lng: number, type: "safe"|"unsafe", reportCount: number }
]
```

### NearbyHelpSeedData (in-memory, not persisted)

```js
[
  { id: string, name: string, lat: number, lng: number, type: "police"|"hospital" }
]
```

### RecordingSession (in-memory)

```js
{
  mediaRecorder: MediaRecorder | null,
  chunks: Blob[],
  startTime: number,       // Date.now()
  timerId: number | null,  // setTimeout handle for 5-min cap
  blobUrl: string | null   // set when recording finalised
}
```

---

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system — essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: SOS message contains coordinates and Maps link

*For any* valid latitude/longitude pair passed to `SOS.buildMessage(coords)`, the returned message text must contain the numeric coordinates and a URL beginning with `https://maps.google.com` (or `https://www.google.com/maps`).

**Validates: Requirements 1.3**

---

### Property 2: SOS produces one SMS link per contact containing coordinates

*For any* non-empty list of TrustedContacts and any coordinates, calling `SOS.trigger()` (or `SOS.buildMessage`) must produce exactly one `sms:` URI per contact, and each URI must contain the emergency message text with the coordinates embedded.

**Validates: Requirements 1.4, 3.7, 4.2**

---

### Property 3: Contact add/read round trip

*For any* valid (name, phone) pair, after `Contacts.add(name, phone)` the result of `Contacts.getAll()` must contain an entry with that exact name and phone, and `localStorage` must contain the serialised contact.

**Validates: Requirements 3.2**

---

### Property 4: Contact delete removes from store

*For any* contact that exists in the Contact_Store, after `Contacts.remove(id)` the result of `Contacts.getAll()` must not contain an entry with that id, and `localStorage` must not contain it either.

**Validates: Requirements 3.6**

---

### Property 5: Call button produces correct tel: URI

*For any* TrustedContact with phone number P, the call button rendered for that contact must have an `href` equal to `tel:P`.

**Validates: Requirements 3.4**

---

### Property 6: Message button produces correct sms: URI

*For any* TrustedContact with phone number P, the message button rendered for that contact must have an `href` starting with `sms:P`.

**Validates: Requirements 3.5**

---

### Property 7: SOS screen always contains 112 fallback

*For any* state of the Contact_Store (empty or non-empty), the SOS result screen rendered by `SOS.showSOSScreen()` must contain a tappable element whose `href` is `tel:112`.

**Validates: Requirements 4.5**

---

### Property 8: Live location geolocation options enforce ≤10 s interval

*For any* call to `LiveLocation.start(duration)`, the options object passed to `navigator.geolocation.watchPosition` must have `maximumAge` ≤ 10 000 ms and `timeout` ≤ 10 000 ms.

**Validates: Requirements 2.1**

---

### Property 9: Live location auto-stops after selected duration

*For any* duration D (15 min, 1 hr, or 3 hr) passed to `LiveLocation.start(D)`, after D milliseconds have elapsed `LiveLocation.stop()` must have been called and the watchId must be cleared.

**Validates: Requirements 2.4**

---

### Property 10: Shake threshold triggers SOS

*For any* sequence of `devicemotion` events where at least 3 consecutive events within a 1-second window each have an acceleration magnitude ≥ 25 m/s², `SOS.trigger()` must be called exactly once.

**Validates: Requirements 6.2**

---

### Property 11: Shake disable stops devicemotion listener

*For any* ShakeDetector that has been enabled, after `ShakeDetector.disable()` is called, subsequent `devicemotion` events must not invoke `SOS.trigger()`.

**Validates: Requirements 6.4**

---

### Property 12: Voice "help me" triggers SOS (case-insensitive)

*For any* speech transcript string that contains the substring "help me" (in any casing), the VoiceAlert `onresult` handler must call `SOS.trigger()`.

**Validates: Requirements 7.2**

---

### Property 13: Voice listener pauses on page hidden and resumes on visible

*For any* active VoiceAlert session, when a `visibilitychange` event fires with `document.hidden === true` the recognition must be aborted; when `document.hidden === false` it must be restarted.

**Validates: Requirements 7.6**

---

### Property 14: SOS auto-starts audio recording

*For any* call to `SOS.trigger()`, `Recorder.startAudio()` must be invoked as part of the same trigger flow (before the SOS screen is shown).

**Validates: Requirements 8.2**

---

### Property 15: Recording finalisation produces download link

*For any* recording session that is stopped (via `Recorder.stop()`) or reaches the 5-minute cap, a `<a download>` element with a valid `blob:` URL must be added to the DOM.

**Validates: Requirements 8.4, 8.5**

---

### Property 16: Safe zone markers match type colour

*For any* SafeZone data entry with `type === "safe"`, the rendered Leaflet circle marker must use a green colour; for `type === "unsafe"` it must use a red colour.

**Validates: Requirements 9.1**

---

### Property 17: Safe zone overlay toggle is reversible

*For any* SafeZone overlay, calling `SafeZone.toggle(false)` followed by `SafeZone.toggle(true)` must result in the same number of visible markers as before the toggle sequence.

**Validates: Requirements 9.4**

---

### Property 18: New community report immediately adds marker

*For any* valid CommunityReport submitted via `SafeZone.addReport(report)`, the marker count on the SafeZone layer must increase by exactly 1 and `localStorage` must contain the new report.

**Validates: Requirements 9.5, 11.2**

---

### Property 19: Community report delete removes marker and store entry

*For any* CommunityReport that exists in localStorage, after `SafeZone.removeReport(id)` the marker count must decrease by 1 and `localStorage` must not contain that report id.

**Validates: Requirements 11.5**

---

### Property 20: Nearby help markers are within 5 km radius

*For any* user coordinates C and any marker M displayed by `NearbyHelp.load(C)`, the haversine distance between C and M must be ≤ 5 km.

**Validates: Requirements 10.1**

---

### Property 21: Nearby help markers have distinct police/hospital styling

*For any* set of nearby help data, markers with `type === "police"` and markers with `type === "hospital"` must have different icon URLs or different colour values.

**Validates: Requirements 10.2**

---

### Property 22: Fake call overlay shows configured caller name

*For any* caller name string N set via `FakeCall.configure(N)`, the overlay rendered by `FakeCall.trigger()` must contain N as visible text.

**Validates: Requirements 5.3**

---

### Property 23: Fake call end/decline removes overlay

*For any* active fake call overlay, calling `FakeCall.end()` must remove the overlay element from the DOM (or set its display to none).

**Validates: Requirements 5.6**

---

## Error Handling

| Scenario | Module | Behaviour |
|----------|--------|-----------|
| Geolocation denied or timed out | SOS, LiveLocation | Show user-facing error message; SOS continues with "location unavailable" in message |
| No trusted contacts on SOS | SOS | Show prompt to add contacts; still show 112 fallback |
| MediaRecorder permission denied | Recorder | Display permission error; SOS alert flow continues uninterrupted |
| SpeechRecognition not supported | VoiceAlert | Hide toggle; show "not supported on this browser" notice |
| DeviceMotionEvent not supported | ShakeDetector | Hide toggle; show "not supported on this device" notice |
| localStorage quota exceeded | Storage | Catch `QuotaExceededError`; show toast notification; do not crash |
| Leaflet CDN fails to load | MapView | Show inline error message in map container; non-map features remain functional |
| MediaRecorder reaches 5-minute cap | Recorder | Auto-stop, finalise blob, show download link with a "max duration reached" notice |
| Page hidden during voice listening | VoiceAlert | Abort recognition; resume on `visibilitychange` to visible |
| Fake call overlay already active | FakeCall | Ignore duplicate trigger; do not stack overlays |

All error paths must be caught with `try/catch` or promise `.catch()` — no uncaught exceptions should propagate to the browser console.

---

## Testing Strategy

### Dual Testing Approach

Both unit tests and property-based tests are required. They are complementary:

- **Unit tests** verify specific examples, integration points, and error conditions
- **Property tests** verify universal correctness across randomly generated inputs

### Property-Based Testing

**Library**: [fast-check](https://github.com/dubzzz/fast-check) (JavaScript/TypeScript, browser-compatible)

Each correctness property defined above maps to exactly one property-based test. Tests must be tagged with a comment in the format:

```
// Feature: women-safety-alert-app, Property N: <property_text>
```

**Minimum iterations**: 100 runs per property test (fast-check default is 100; do not lower it).

Example property test skeleton:

```js
// Feature: women-safety-alert-app, Property 1: SOS message contains coordinates and Maps link
fc.assert(
  fc.property(
    fc.float({ min: -90, max: 90 }),   // lat
    fc.float({ min: -180, max: 180 }), // lng
    (lat, lng) => {
      const msg = SOS.buildMessage({ lat, lng });
      return msg.text.includes(String(lat))
          && msg.text.includes(String(lng))
          && msg.mapsUrl.startsWith('https://');
    }
  ),
  { numRuns: 100 }
);
```

### Unit Tests

Unit tests should cover:

- **Specific examples**: adding a contact with a known phone number, verifying the exact `tel:` href
- **Edge cases**: empty contact list on SOS, geolocation error path, MediaRecorder permission denied
- **Integration points**: `SOS.trigger()` calling `Recorder.startAudio()` and `Contacts.getAll()` in sequence
- **DOM rendering**: contact list renders correct number of items, SOS screen contains 112 link

Avoid writing unit tests that duplicate what property tests already cover (e.g., do not write 100 individual "add contact" unit tests).

### Test File Organisation

Since the app is a single HTML file, tests should be written in a companion test file (e.g., `women-safety-alert-app.test.js`) that imports the extracted module functions. The modules should be written so their core logic functions are exportable (or testable via a test harness that stubs `localStorage`, `navigator.geolocation`, `MediaRecorder`, `SpeechRecognition`, and `DeviceMotionEvent`).

### Browser API Stubs Required

| API | Stub approach |
|-----|--------------|
| `navigator.geolocation` | Replace with object exposing `getCurrentPosition` / `watchPosition` / `clearWatch` |
| `localStorage` | Use in-memory map mock |
| `MediaRecorder` | Mock class with `start()`, `stop()`, `ondataavailable` |
| `SpeechRecognition` | Mock class with `start()`, `abort()`, `onresult` |
| `DeviceMotionEvent` | Dispatch synthetic events via `window.dispatchEvent` |
| `Leaflet (L)` | Lightweight stub returning chainable mock objects |
