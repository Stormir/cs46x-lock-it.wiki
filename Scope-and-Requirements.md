1. [User Goals](#User-goals)
1. [Core Features](#core-features)
1. [Technical Architecture Summary](#technical-architecture-summary)
1. [Project Risks](#Project-risks)
1. [Testing](#testing)

## User Goals
- Feel safe and respected when interacting with others
- Trust that profiles and interactions are authentic
- Maintain control over visibility, engagement, and personal data
- Access clear, transparent safety and reporting tools

## Core Features 

### Authentication & Onboarding
- Account creation via email or phone number
- Verification email confirmation
- Guided onboarding/tutorial explaining expectations and safety tools
- Login via email/phone (AI facial recognition)

### Account Management
- Profile creation and editing (photos, interests, preferences)
- Account hide/deactivate without data loss
- Notification customization
- Subscription management (post–free trial; stretch goal)

### Matching & Discovery
- Profile preview before publishing
- View and swipe on other profiles
- Hide/unhide profile
- View matches and matched profiles

### Messaging & Engagement
- Text and multimedia messaging between matched users
- Sensitive-content warnings before viewing messages
- Ability to unmatch at any time

### Safety & Consent Features
- Mandatory visibility of community guidelines
- User reporting and moderation workflow
- Blocking users
- Trusted contact feature with:
  - Name/photo sharing
  - Optional live updates during dates

### Camera Capture & Facial Verification
- Real-time camera access using browser MediaDevices API
- Capture still images for profile creation and verification
- Integration with MediaPipe Tasks Vision for face detection
- Pre-validation to ensure:
  - A real human face is present
  - Face is centered and clearly visible
- Supports biometric verification pipeline with backend (CompreFace)
- Prevents spoofing via:
  - Multiple frame checks
  - Liveness heuristics (stretch goal)
- Secure handling of captured media:
  - Temporary in-memory processing before upload
  - Uploaded only after user consent

### Support & Feedback
- Access to dating safety resources
- In-app reporting for harassment or misconduct
- User feedback submission


## Technical Architecture Summary (As of January 2026)

### Frontend
- Technologies: React, TypeScript
- Responsibility: User interaction, account management, messaging UI

### Backend
- Technologies: Supabase (Auth, Database, Storage, Realtime)
- Responsibility: Authentication, business logic, persistence, security

### Database
- Technology: Supabase 
- Requirements: Data integrity, Row-Level Security (RLS), minimal retention

### AI / Biometric Verification Service
- Technology: CompreFace (Self-hosted Face Recognition API)
- Responsibility: Facial verification, Supporting moderation workflows for suspicious users

### Media Processing Pipeline
- Client captures image → runs MediaPipe face detection
- Valid image sent securely to backend
- Backend forwards to CompreFace for verification
- Result stored with user verification status

## Key System Requirements & Metrics

### Performance & Responsiveness
- App loads within acceptable mobile PWA standards
- Messaging updates delivered near real-time
- Responsive UI across mobile and desktop

### Security & Privacy
- Supabase-managed password hashing and session lifecycle
- User ownership of data with minimal retention for moderation

## Project Risks
- User distrust if safety features are unclear or inconsistent
- Scope creep from advanced features (AI checks)
- Dependency on third-party services (limits, free tier constraints)
- Sensitive nature of data requiring strict privacy enforcement

## Testing
Testing will validate:
- Auth and verification flows
- Permission and data isolation via RLS
- Messaging reliability and content warnings
- Reporting, blocking, and trusted contact workflows
- Usability and clarity of safety features
