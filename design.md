# AIRakshaka – System Design Document

## 1. System Overview

AIRakshaka is an offline AI-powered mobile application designed to provide emergency first-aid guidance during the Golden Hour in rural India. The system operates entirely offline after installation and uses on-device AI models and preloaded medical protocols.

The system architecture consists of:

- Mobile Application (Android-first approach)
- On-device AI engine
- Local emergency protocol database
- SMS-based alert system
- GPS location integration

---

## 2. High-Level Architecture

User → Mobile App Interface → On-Device AI Engine → Local Medical Database → Guided Response

If emergency alert triggered:
App → GPS Module → SMS Service → Family / Nearby Hospital

---

## 3. Core Components

### 3.1 User Interface Layer
- Simple emergency selection buttons
- Voice input option
- Multilingual support (Hindi + regional languages)
- Large icons for low literacy users

### 3.2 On-Device AI Engine
- Lightweight quantized language model (small LLM)
- Rule-based medical logic layer
- Symptom-based decision tree
- Works without internet

### 3.3 Local Medical Protocol Database
- Preloaded first-aid instructions
- Structured emergency response data (JSON format)
- Based on validated first-aid standards (WHO/Red Cross inspired frameworks)

### 3.4 Voice Assistance Module
- Offline speech-to-text
- Offline text-to-speech
- Step-by-step spoken guidance

### 3.5 Emergency Alert System
- One-tap "Send Alert" button
- SMS sent to:
  - Pre-registered family contacts
  - Nearest medical center (if number available)
- SMS contains:
  - Emergency type
  - GPS coordinates
  - Time stamp

### 3.6 GPS Module
- Retrieves device location
- Embeds coordinates in SMS
- Works without internet (GPS satellite based)

---

## 4. Data Flow

1. User selects emergency or describes symptoms.
2. AI engine analyzes input using local model.
3. AI matches symptoms with emergency protocol.
4. Step-by-step instructions displayed and spoken.
5. User may trigger emergency alert.
6. App sends SMS with location and emergency details.

---

## 5. Offline Strategy

- All AI models stored locally.
- Emergency protocols stored locally.
- SMS-based communication used instead of internet.
- App optimized for low-storage rural smartphones.

---

## 6. Scalability Plan

Future upgrades may include:
- Integration with government emergency systems
- Real-time hospital availability sync (when internet available)
- AI-based snake species recognition via camera
- Community responder network

---

## 7. Safety & Ethical Considerations

- Clear disclaimer: App provides first-aid guidance, not medical diagnosis.
- Instructions aligned with standard emergency response guidelines.
- User data stored locally and not shared without consent.

---

## 8. Technical Stack (Proposed)

- Android (Kotlin)
- On-device AI model (Quantized LLM)
- Local database (SQLite / JSON storage)
- SMS API (Native Android SMS manager)
- GPS via Android Location Services
