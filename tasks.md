# Implementation Plan: Women Safety Alert App

## Overview

Build a single self-contained `women-safety-alert-app.html` file with all 11 safety features implemented as inline CSS and JavaScript modules. A companion `women-safety-alert-app.test.js` file covers property-based tests (fast-check) and unit tests for all modules.

## Tasks

- [x] 1. Scaffold the single HTML file and core infrastructure
  - Create `women-safety-alert-app.html` with `<style>`, `<body>` tab layout, and `<script>` skeleton
  - Implement the `Storage` module (`get`, `set`, `remove` with `QuotaExceededError` handling)
  - Implement the `App` controller (`init`, `switchTab`) and fixed-position SOS button overlay
  - Add Leaflet.js CDN `<script>` tag and graceful fallback if CDN fails to load
  - _Requirements: 12.1, 12.2, 12.3, 12.4, 12.5_

  - [ ]* 1.1 Write property test for Storage round-trip
    - **Property 3: Contact add/read round trip**
    - **Validates: Requirements 3.2**

- [x] 2. Implement Contacts module
  - [x] 2.1 Implement `Contacts.add`, `Contacts.remove`, `Contacts.getAll`, `Contacts.render`
    - Persist to localStorage under key `"contacts"` using the `TrustedContact` data model
    - Render list with call (`tel:`) and message (`sms:`) buttons per contact
    - _Requirements: 3.1, 3.2, 3.3, 3.4, 3.5, 3.6_

  - [ ]* 2.2 Write property test for contact add/read round trip
    - **Property 3: Contact add/read round trip**
    - **Validates: Requirements 3.2**

  - [ ]* 2.3 Write property test for contact delete removes from store
    - **Property 4: Contact delete removes from store**
    - **Validates: Requirements 3.6**

  - [ ]* 2.4 Write property test for call button tel: URI
    - **Property 5: Call button produces correct tel: URI**
    - **Validates: Requirements 3.4**

  - [ ]* 2.5 Write property test for message button sms: URI
    - **Property 6: Message button produces correct sms: URI**
    - **Validates: Requirements 3.5**

  - [ ]* 2.6 Write unit tests for Contacts module
    - Test empty list, duplicate prevention, and DOM render count
    - _Requirements: 3.1, 3.3, 3.7_

- [x] 3. Implement SOS module
  - [x] 3.1 Implement `SOS.buildMessage`, `SOS.showSOSScreen`, `SOS.trigger`
    - `buildMessage` returns `{ text, mapsUrl, smsLinks[] }` with coordinates and Google Maps URL
    - `showSOSScreen` renders SMS links, `tel:` for first contact, and 112 fallback button
    - `trigger` requests geolocation (8 s timeout), calls `Recorder.startAudio()`, then shows SOS screen
    - Handle geolocation error with "location unavailable" fallback
    - Handle empty contact list with prompt to add contacts
    - _Requirements: 1.1, 1.2, 1.3, 1.4, 1.5, 1.6, 4.1, 4.2, 4.3, 4.4, 4.5_

  - [ ]* 3.2 Write property test for SOS message contains coordinates and Maps link
    - **Property 1: SOS message contains coordinates and Maps link**
    - **Validates: Requirements 1.3**

  - [ ]* 3.3 Write property test for SOS produces one SMS link per contact
    - **Property 2: SOS produces one SMS link per contact containing coordinates**
    - **Validates: Requirements 1.4, 3.7, 4.2**

  - [ ]* 3.4 Write property test for SOS screen always contains 112 fallback
    - **Property 7: SOS screen always contains 112 fallback**
    - **Validates: Requirements 4.5**

  - [ ]* 3.5 Write property test for SOS auto-starts audio recording
    - **Property 14: SOS auto-starts audio recording**
    - **Validates: Requirements 8.2**

  - [ ]* 3.6 Write unit tests for SOS module
    - Test geolocation error path, empty contacts prompt, and 112 link presence
    - _Requirements: 1.5, 4.4, 4.5_

- [x] 4. Checkpoint — Ensure all tests pass
  - Ensure all tests pass, ask the user if questions arise.

- [x] 5. Implement LiveLocation module
  - [x] 5.1 Implement `LiveLocation.start`, `LiveLocation.stop`, `LiveLocation.getLastCoords`
    - Use `navigator.geolocation.watchPosition` with `maximumAge ≤ 10000` and `timeout ≤ 10000`
    - Support duration options: 15 min, 1 hr, 3 hr; auto-stop via `setTimeout`
    - Display shareable coordinate text when active; show permission error if denied
    - _Requirements: 2.1, 2.2, 2.3, 2.4, 2.5, 2.6_

  - [ ]* 5.2 Write property test for geolocation options enforce ≤10 s interval
    - **Property 8: Live location geolocation options enforce ≤10 s interval**
    - **Validates: Requirements 2.1**

  - [ ]* 5.3 Write property test for live location auto-stops after selected duration
    - **Property 9: Live location auto-stops after selected duration**
    - **Validates: Requirements 2.4**

  - [ ]* 5.4 Write unit tests for LiveLocation module
    - Test permission denied error message, shareable URL format, and stop notification
    - _Requirements: 2.5, 2.6_

- [x] 6. Implement MapView module and wire map tab
  - [x] 6.1 Implement `MapView.init`, `MapView.setCenter`, `MapView.updateUserMarker`
    - Initialise Leaflet map in the Map tab container
    - Show inline error if Leaflet CDN failed to load
    - _Requirements: 12.2, 12.5_

  - [ ]* 6.2 Write unit tests for MapView module
    - Test graceful degradation when Leaflet is unavailable
    - _Requirements: 12.5_

- [x] 7. Implement SafeZone module
  - [x] 7.1 Implement `SafeZone.init`, `SafeZone.load`, `SafeZone.addReport`, `SafeZone.removeReport`, `SafeZone.toggle`
    - Seed sample safe/unsafe markers on first load
    - Colour-code markers: green for safe, red for unsafe
    - Persist community reports to localStorage under `"community_reports"`
    - Show popup with label and report count on marker click
    - _Requirements: 9.1, 9.2, 9.3, 9.4, 9.5_

  - [ ]* 7.2 Write property test for safe zone markers match type colour
    - **Property 16: Safe zone markers match type colour**
    - **Validates: Requirements 9.1**

  - [ ]* 7.3 Write property test for safe zone overlay toggle is reversible
    - **Property 17: Safe zone overlay toggle is reversible**
    - **Validates: Requirements 9.4**

  - [ ]* 7.4 Write property test for new community report immediately adds marker
    - **Property 18: New community report immediately adds marker**
    - **Validates: Requirements 9.5, 11.2**

  - [ ]* 7.5 Write property test for community report delete removes marker and store entry
    - **Property 19: Community report delete removes marker and store entry**
    - **Validates: Requirements 11.5**

  - [ ]* 7.6 Write unit tests for SafeZone module
    - Test sample seed data renders on load, popup content, and localStorage persistence
    - _Requirements: 9.2, 9.3, 11.3, 11.4_

- [x] 8. Implement NearbyHelp module
  - [x] 8.1 Implement `NearbyHelp.init`, `NearbyHelp.load`, `NearbyHelp.isWithinRadius`
    - Seed sample police and hospital markers within 5 km of user coords
    - Use haversine formula in `isWithinRadius` to filter markers
    - Differentiate police vs hospital with distinct icons/colours
    - Show popup with name and "Get Directions" Google Maps link
    - Fall back to default coordinates with notice if geolocation unavailable
    - _Requirements: 10.1, 10.2, 10.3, 10.4, 10.5_

  - [ ]* 8.2 Write property test for nearby help markers within 5 km radius
    - **Property 20: Nearby help markers are within 5 km radius**
    - **Validates: Requirements 10.1**

  - [ ]* 8.3 Write property test for nearby help markers have distinct police/hospital styling
    - **Property 21: Nearby help markers have distinct police/hospital styling**
    - **Validates: Requirements 10.2**

  - [ ]* 8.4 Write unit tests for NearbyHelp module
    - Test fallback to default coords, "Get Directions" link format, and marker count
    - _Requirements: 10.3, 10.4, 10.5_

- [x] 9. Checkpoint — Ensure all tests pass
  - Ensure all tests pass, ask the user if questions arise.

- [x] 10. Implement Community Alerts UI (Report form and list)
  - [x] 10.1 Build "Report Unsafe Area" form in the Community tab
    - Fields: description text, option to use current location or tap map point
    - On submit: call `SafeZone.addReport`, show non-blocking toast notification
    - Display list of all reports with description, coordinates, timestamp, and delete button
    - _Requirements: 11.1, 11.2, 11.3, 11.4, 11.5_

  - [ ]* 10.2 Write unit tests for Community Alerts UI
    - Test form submission adds entry to list, toast appears, and delete removes entry
    - _Requirements: 11.2, 11.4, 11.5_

- [x] 11. Implement FakeCall module
  - [x] 11.1 Implement `FakeCall.configure`, `FakeCall.trigger`, `FakeCall.answer`, `FakeCall.end`
    - Full-screen overlay within 3 s of trigger, showing configured caller name and ringing animation
    - Play ringtone via Web Audio API or `<audio>` element
    - Answer transitions to in-call screen with incrementing timer
    - End/Decline dismisses overlay; ignore duplicate triggers
    - _Requirements: 5.1, 5.2, 5.3, 5.4, 5.5, 5.6_

  - [ ]* 11.2 Write property test for fake call overlay shows configured caller name
    - **Property 22: Fake call overlay shows configured caller name**
    - **Validates: Requirements 5.3**

  - [ ]* 11.3 Write property test for fake call end/decline removes overlay
    - **Property 23: Fake call end/decline removes overlay**
    - **Validates: Requirements 5.6**

  - [ ]* 11.4 Write unit tests for FakeCall module
    - Test duplicate trigger guard, timer increments, and ringtone element presence
    - _Requirements: 5.2, 5.4, 5.5_

- [x] 12. Implement ShakeDetector module
  - [x] 12.1 Implement `ShakeDetector.enable`, `ShakeDetector.disable`, `ShakeDetector.isSupported`
    - Listen to `devicemotion` events; track last 3 acceleration magnitudes within 1-second window
    - Trigger `SOS.trigger()` when ≥3 consecutive events ≥25 m/s² within 1 s
    - Settings toggle to enable/disable; hide toggle and show notice if unsupported
    - _Requirements: 6.1, 6.2, 6.3, 6.4, 6.5_

  - [ ]* 12.2 Write property test for shake threshold triggers SOS
    - **Property 10: Shake threshold triggers SOS**
    - **Validates: Requirements 6.2**

  - [ ]* 12.3 Write property test for shake disable stops devicemotion listener
    - **Property 11: Shake disable stops devicemotion listener**
    - **Validates: Requirements 6.4**

  - [ ]* 12.4 Write unit tests for ShakeDetector module
    - Test below-threshold events do not trigger SOS, unsupported browser notice
    - _Requirements: 6.2, 6.5_

- [x] 13. Implement VoiceAlert module
  - [x] 13.1 Implement `VoiceAlert.start`, `VoiceAlert.stop`, `VoiceAlert.isSupported`
    - Use `SpeechRecognition` in continuous mode; trigger `SOS.trigger()` on "help me" (case-insensitive)
    - Show microphone indicator when active
    - Pause on `visibilitychange` hidden, resume on visible
    - Hide toggle and show notice if unsupported
    - _Requirements: 7.1, 7.2, 7.3, 7.4, 7.5, 7.6_

  - [ ]* 13.2 Write property test for voice "help me" triggers SOS (case-insensitive)
    - **Property 12: Voice "help me" triggers SOS (case-insensitive)**
    - **Validates: Requirements 7.2**

  - [ ]* 13.3 Write property test for voice listener pauses on page hidden and resumes on visible
    - **Property 13: Voice listener pauses on page hidden and resumes on visible**
    - **Validates: Requirements 7.6**

  - [ ]* 13.4 Write unit tests for VoiceAlert module
    - Test microphone indicator visibility, unsupported browser notice, and non-matching transcript
    - _Requirements: 7.4, 7.5_

- [x] 14. Implement Recorder module
  - [x] 14.1 Implement `Recorder.startAudio`, `Recorder.startVideo`, `Recorder.stop`, `Recorder.isSupported`
    - Use `MediaRecorder` API; enforce 5-minute cap via `setTimeout`
    - Show recording indicator and elapsed time counter while active
    - On stop or cap: finalise blob, create `<a download>` link, show "max duration reached" notice if capped
    - Display permission error and continue SOS flow if denied
    - _Requirements: 8.1, 8.2, 8.3, 8.4, 8.5, 8.6_

  - [ ]* 14.2 Write property test for recording finalisation produces download link
    - **Property 15: Recording finalisation produces download link**
    - **Validates: Requirements 8.4, 8.5**

  - [ ]* 14.3 Write unit tests for Recorder module
    - Test permission denied path, elapsed timer display, and 5-minute cap notice
    - _Requirements: 8.3, 8.6_

- [x] 15. Checkpoint — Ensure all tests pass
  - Ensure all tests pass, ask the user if questions arise.

- [x] 16. Wire all modules together and finalise the HTML file
  - [x] 16.1 Call `App.init()` on `DOMContentLoaded`, bootstrapping all modules in dependency order
    - Wire ShakeDetector and VoiceAlert to call `SOS.trigger()`
    - Wire LiveLocation updates to `MapView.updateUserMarker`
    - Wire Community tab form to `SafeZone.addReport`
    - Wire Settings tab toggles to `ShakeDetector.enable/disable` and `VoiceAlert.start/stop`
    - Persist and restore `AppSettings` from localStorage on load
    - _Requirements: 1.6, 6.3, 7.3, 12.1, 12.3, 12.4_

  - [ ]* 16.2 Write integration tests for full SOS trigger flow
    - Verify `SOS.trigger()` calls `Recorder.startAudio()` and `Contacts.getAll()` in sequence
    - Verify SOS screen renders SMS links for all stored contacts
    - _Requirements: 1.4, 4.1, 4.2, 8.2_

- [x] 17. Set up test harness and browser API stubs
  - Create `women-safety-alert-app.test.js` with fast-check imported and all browser API stubs
    - Stub `navigator.geolocation`, `localStorage` (in-memory map), `MediaRecorder`, `SpeechRecognition`, `DeviceMotionEvent`, and Leaflet (`L`)
    - Export or expose module functions for testing via a test harness object
    - _Requirements: 12.5_

- [x] 18. Final checkpoint — Ensure all tests pass
  - Ensure all tests pass, ask the user if questions arise.

## Notes

- Tasks marked with `*` are optional and can be skipped for a faster MVP
- Each task references specific requirements for traceability
- Property tests use fast-check with a minimum of 100 runs per property
- Unit tests cover specific examples, edge cases, and integration points not covered by property tests
- All 23 correctness properties from the design document are covered by property-based test sub-tasks
