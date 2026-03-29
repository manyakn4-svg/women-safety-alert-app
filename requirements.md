# Requirements Document

## Introduction

A single-file, self-contained web application (HTML + CSS + JavaScript) designed to enhance personal safety for women. The app provides emergency alerting, live location sharing, trusted contact management, fake call simulation, shake/voice activation, audio/video recording, safe route guidance, nearby help discovery, and community-based unsafe area reporting — all within one HTML file with no external build step required.

## Glossary

- **App**: The Women Safety Alert single-page HTML application
- **User**: The person using the App for personal safety
- **SOS_Button**: The primary large red emergency trigger button in the UI
- **Alert**: An emergency notification sent to one or more Trusted_Contacts
- **Trusted_Contact**: A family member or friend stored by the User for emergency communication
- **Location_Service**: The browser Geolocation API used to obtain the User's coordinates
- **Map_View**: The embedded Leaflet.js map rendered inside the App
- **Fake_Call**: A simulated incoming phone call UI overlay triggered by the User
- **Shake_Detector**: The device motion event listener that detects phone shaking
- **Voice_Listener**: The Web Speech API recognition component that listens for trigger keywords
- **Recorder**: The MediaRecorder API component that captures audio or video
- **Safe_Zone_Overlay**: The map layer that visualises safe and unsafe areas using community data
- **Nearby_Help_Layer**: The map layer that displays police stations and hospitals near the User
- **Community_Report**: A User-submitted report marking a location as unsafe
- **SMS_Fallback**: A `sms:` URI link generated when internet-based messaging is unavailable
- **Contact_Store**: The localStorage-backed data store for Trusted_Contacts

---

## Requirements

### Requirement 1: Emergency SOS Button

**User Story:** As a User, I want a single large, prominent button to trigger an emergency alert, so that I can call for help instantly without navigating menus.

#### Acceptance Criteria

1. THE App SHALL render the SOS_Button as the most visually prominent element on the main screen, with a minimum touch target of 120 × 120 px and a red background colour.
2. WHEN the User taps or clicks the SOS_Button, THE App SHALL immediately acquire the User's current coordinates via the Location_Service.
3. WHEN the User taps or clicks the SOS_Button, THE App SHALL compose an emergency message containing the User's coordinates and a Google Maps deep-link and display it for copying or sharing.
4. WHEN the User taps or clicks the SOS_Button, THE App SHALL trigger alerts to all stored Trusted_Contacts simultaneously.
5. IF the Location_Service returns an error, THEN THE App SHALL send the alert with a "location unavailable" notice rather than silently failing.
6. THE App SHALL keep the SOS_Button accessible from every screen or tab within the App without requiring scrolling.

---

### Requirement 2: Live Location Sharing

**User Story:** As a User, I want to share my real-time location with trusted contacts, so that they can track me during a journey or emergency.

#### Acceptance Criteria

1. WHEN the User activates live location sharing, THE Location_Service SHALL begin continuous geolocation updates at an interval no greater than 10 seconds.
2. WHEN a location update is received, THE Map_View SHALL re-centre on the User's new coordinates and update the User's marker position.
3. THE App SHALL allow the User to select a tracking duration of 15 minutes, 1 hour, or 3 hours before starting live sharing.
4. WHEN the selected tracking duration expires, THE App SHALL automatically stop the Location_Service and notify the User that sharing has ended.
5. WHEN live sharing is active, THE App SHALL display a shareable URL or text containing the latest coordinates that the User can send to Trusted_Contacts.
6. IF the Location_Service is denied by the browser, THEN THE App SHALL display a clear permission error message and guide the User to enable location access.

---

### Requirement 3: Trusted Contacts List

**User Story:** As a User, I want to manage a list of trusted people, so that I can quickly alert or contact them in an emergency.

#### Acceptance Criteria

1. THE App SHALL provide a form to add a Trusted_Contact with at minimum a name and a phone number field.
2. WHEN the User submits a valid Trusted_Contact form, THE Contact_Store SHALL persist the contact to localStorage so it survives page reloads.
3. THE App SHALL display all stored Trusted_Contacts in a list with a call button and a message button per contact.
4. WHEN the User taps the call button for a Trusted_Contact, THE App SHALL open a `tel:` URI for that contact's phone number.
5. WHEN the User taps the message button for a Trusted_Contact, THE App SHALL open an `sms:` URI pre-filled with a default safety check-in message.
6. THE App SHALL allow the User to delete a Trusted_Contact, and THE Contact_Store SHALL remove the entry from localStorage immediately.
7. WHEN an Alert is triggered, THE App SHALL generate alert links for every Trusted_Contact stored in the Contact_Store.

---

### Requirement 4: Auto Call / SMS Alert

**User Story:** As a User, I want the app to automatically initiate a call or SMS to my emergency contact when SOS is triggered, so that help is summoned even if I cannot operate the phone manually.

#### Acceptance Criteria

1. WHEN the SOS_Button is activated and at least one Trusted_Contact exists, THE App SHALL open a `tel:` URI for the first Trusted_Contact to initiate a call.
2. WHEN the SOS_Button is activated, THE App SHALL generate an `sms:` URI for each Trusted_Contact pre-filled with the emergency message including coordinates.
3. THE App SHALL display all generated SMS links as tappable buttons so the User or a bystander can send them with one tap.
4. IF no Trusted_Contact is stored when the SOS_Button is activated, THEN THE App SHALL display a prompt directing the User to add contacts before the next emergency.
5. THE App SHALL include the national emergency number (112) as a one-tap call fallback on the SOS screen regardless of stored contacts.

---

### Requirement 5: Fake Call Feature

**User Story:** As a User, I want to trigger a fake incoming call on my screen, so that I can excuse myself from an uncomfortable or threatening situation.

#### Acceptance Criteria

1. THE App SHALL provide a "Fake Call" button accessible from the main navigation.
2. WHEN the User activates the Fake Call feature, THE App SHALL display a full-screen incoming call overlay within 3 seconds, showing a configurable caller name and a ringing animation.
3. THE App SHALL allow the User to configure the fake caller name before triggering the call.
4. WHEN the fake call overlay is displayed, THE App SHALL play a ringtone sound using the Web Audio API or an `<audio>` element.
5. WHEN the User taps "Answer" on the fake call overlay, THE App SHALL transition to a simulated in-call screen showing an incrementing call timer.
6. WHEN the User taps "End Call" or "Decline", THE App SHALL dismiss the overlay and return to the previous screen.

---

### Requirement 6: Shake to Alert

**User Story:** As a User, I want shaking my phone to trigger an SOS alert, so that I can call for help without unlocking or looking at my screen.

#### Acceptance Criteria

1. THE Shake_Detector SHALL listen to `devicemotion` events when the App is open in the foreground.
2. WHEN the device acceleration magnitude exceeds 25 m/s² for at least 3 consecutive motion events within a 1-second window, THE Shake_Detector SHALL trigger the same alert flow as the SOS_Button.
3. THE App SHALL display a toggle in settings to enable or disable the Shake_Detector.
4. WHEN the Shake_Detector is disabled via the settings toggle, THE App SHALL stop listening to `devicemotion` events.
5. IF the browser does not support `DeviceMotionEvent`, THEN THE App SHALL hide the shake settings toggle and display a "not supported on this device" notice.

---

### Requirement 7: Voice Activation

**User Story:** As a User, I want to say a keyword to trigger an alert, so that I can call for help hands-free.

#### Acceptance Criteria

1. THE Voice_Listener SHALL use the Web Speech API (`SpeechRecognition`) to continuously listen for speech when activated.
2. WHEN the recognised speech contains the phrase "help me" (case-insensitive), THE Voice_Listener SHALL trigger the same alert flow as the SOS_Button.
3. THE App SHALL provide a toggle to start and stop the Voice_Listener.
4. WHEN the Voice_Listener is active, THE App SHALL display a visible microphone indicator so the User knows listening is in progress.
5. IF the browser does not support `SpeechRecognition`, THEN THE App SHALL hide the voice activation toggle and display a "not supported on this browser" notice.
6. WHEN the Voice_Listener loses focus or the page is hidden, THE App SHALL pause recognition and resume when the page becomes visible again.

---

### Requirement 8: Audio / Video Recording

**User Story:** As a User, I want to record audio or video during an emergency, so that evidence is captured automatically.

#### Acceptance Criteria

1. THE App SHALL provide buttons to start audio-only recording and audio+video recording using the MediaRecorder API.
2. WHEN the SOS_Button is activated, THE Recorder SHALL automatically start audio recording without requiring additional User interaction.
3. WHEN recording is active, THE App SHALL display a visible recording indicator and an elapsed time counter.
4. WHEN the User stops recording or the recording reaches a maximum duration of 5 minutes, THE Recorder SHALL finalise the media blob and offer a download link.
5. THE App SHALL store completed recordings as downloadable blobs in the browser session so the User can save them locally.
6. IF the browser denies microphone or camera permission, THEN THE App SHALL display a permission error and continue the alert flow without recording.

---

### Requirement 9: Safe / Unsafe Area Indicator

**User Story:** As a User, I want to see safe and unsafe areas on the map, so that I can choose safer routes.

#### Acceptance Criteria

1. THE Safe_Zone_Overlay SHALL render on the Map_View as colour-coded circle markers: green for community-reported safe areas and red for community-reported unsafe areas.
2. THE App SHALL seed the Safe_Zone_Overlay with a set of sample data points on first load so the feature is demonstrable without live API access.
3. WHEN the User taps a Safe_Zone_Overlay marker, THE Map_View SHALL display a popup with the area label and the report count.
4. THE App SHALL provide a toggle to show or hide the Safe_Zone_Overlay on the Map_View.
5. WHEN a new Community_Report is submitted, THE Safe_Zone_Overlay SHALL update immediately to include the new marker without requiring a page reload.

---

### Requirement 10: Nearby Help

**User Story:** As a User, I want to see police stations and hospitals near my location on the map, so that I can reach help quickly.

#### Acceptance Criteria

1. WHEN the User opens the map tab or requests nearby help, THE Nearby_Help_Layer SHALL display markers for police stations and hospitals within a 5 km radius of the User's current coordinates.
2. THE App SHALL differentiate police station markers from hospital markers using distinct icons or colours.
3. WHEN the User taps a Nearby_Help_Layer marker, THE Map_View SHALL display a popup with the place name and a "Get Directions" link that opens Google Maps navigation.
4. THE App SHALL seed the Nearby_Help_Layer with sample nearby locations so the feature is demonstrable without a live Places API key.
5. IF the Location_Service is unavailable, THEN THE Nearby_Help_Layer SHALL display sample data centred on a default coordinate and notify the User that actual proximity cannot be determined.

---

### Requirement 11: Community Alerts

**User Story:** As a User, I want to report unsafe areas and see reports from others, so that the community can collectively avoid dangerous locations.

#### Acceptance Criteria

1. THE App SHALL provide a "Report Unsafe Area" form with fields for a description and the option to use the User's current location or tap a point on the Map_View.
2. WHEN the User submits a Community_Report, THE App SHALL store the report in localStorage and add a red marker to the Safe_Zone_Overlay immediately.
3. THE App SHALL display a list of all Community_Reports with the description, coordinates, and submission timestamp.
4. WHEN a new Community_Report is added, THE App SHALL display a non-blocking notification to inform the User that the report has been saved.
5. THE App SHALL allow the User to delete their own Community_Reports, and THE Safe_Zone_Overlay SHALL remove the corresponding marker immediately.

---

### Requirement 12: Single-File Deliverable

**User Story:** As a developer, I want the entire app delivered as one HTML file, so that it can be opened directly in any browser without a build step or server.

#### Acceptance Criteria

1. THE App SHALL be contained within a single `.html` file with all CSS in a `<style>` block and all JavaScript in a `<script>` block.
2. THE App SHALL load Leaflet.js from a CDN `<script>` tag so map functionality is available without local dependencies.
3. THE App SHALL function correctly when opened via `file://` protocol in a modern browser (Chrome 110+, Firefox 110+, Safari 16+).
4. THE App SHALL use localStorage for all persistent data so no backend server is required.
5. THE App SHALL degrade gracefully when optional browser APIs (DeviceMotion, SpeechRecognition, MediaRecorder) are unavailable, displaying informative notices rather than throwing uncaught errors.
