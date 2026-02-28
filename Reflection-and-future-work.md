#  Technical Debt & Future Work

## Sprint 1
### Purpose
-------
This section documents intentional technical debt decisions made during Sprint 1.
These choices were made to prioritize stability, safety, and delivery of core
“Manage Account” functionality while avoiding premature complexity.

Technical debt here is NOT accidental, it is meant to be tracked, justified, and revisited.

### A. Data Initialization Strategy
-------

Decision (Sprint 1):
- Use a DATABASE TRIGGER to create default rows for new users.

Why:
- Guarantees that required rows (accounts, notification_prefs, verification_status)
  always exist for every authenticated user.
- Prevents missing-row bugs and race conditions in the frontend.
- Avoids scattering “create row if missing” safety checks throughout the codebase.

Tradeoff / Technical Debt:
- Adds database-level logic that must be understood by future developers.
- Triggers can be harder to debug than client-side logic.

Future Change:
- If application logic becomes more complex, triggers could be replaced with
  explicit backend services or server-side APIs.
- Trigger logic should be documented and tested as schema evolves.


### B. Email Updates
-------

Decision (Sprint 1):
- Allow users to update their email using Supabase Auth.
- Reuse existing email verification messaging and flows.
- Restrict unverified users to account/settings-only access.

Why:
- Email is a core part of “Manage Account” and user expectations.
- Verification flows are already required at signup, so this does not introduce
  an entirely new system.
- Avoids deferring a fundamental account feature into later sprints.

Tradeoff / Technical Debt:
- Adds additional UI states (pending verification).
- Requires careful routing and messaging to avoid user confusion.

Future Change:
- Verification logic may be expanded or unified with other verification systems
  (photo ID, background check).
- Additional safeguards (recent login requirement, audit logs) may be added.


### C. Account Deletion Strategy
-------

Decision (Sprint 1):
- Use SOFT DELETE for account deletion.
- Mark accounts as deleted with a timestamp and sign the user out.

Why:
- Safer during early development and testing.
- Prevents irreversible data loss due to bugs.
- Avoids complex cascading deletes and admin privileges.

Tradeoff / Technical Debt:
- Deleted data still exists in the database.
- Requires consistent filtering and RLS enforcement.

Future Change:
- Implement scheduled hard-delete cleanup jobs.
- Introduce user-facing “grace period” recovery flows.
- Support true GDPR-style permanent deletion.


### D. Deferred Features
-------

Deferred in Sprint 1:
- Photo ID verification
- Background check
- Subscription management
- Push notification delivery

Why:
- These features require additional services, workflows, and policies.
- Stubbing them allows UI and data models to stabilize early.

Future Change:
- Implement verification pipelines with admin review.
- Build push notification delivery system.
- Replace simple toggles with more granular preference models.

## Sprint 3
## AI Verification Direction: YOLOv5 vs CompreFace
-------
### Decision Context 
During Sprint 2, we evaluated two AI approaches for identity verification: 
- YOLOv5 (object detection model)
- CompreFace (facial recognition system)

This decision directly impacts one of LockIt's main objectives: Lockit prioritizes security before account creation by verifying that a real person matches a valid government ID.

-------

### Main Objective of LockIt (AI Verification)
Before allowing a user to fully register, we want the system to:

1. Upload a valid form of identification: 
- Drivers License
- Passport 
- School ID 
2. Confirm the uploaded document is an actual ID (not a random image)
3. Take a live selfie
4. Compare the selfie to the face on the ID
5. Confirm the person matches the ID 

This prevents:

- Fake Identities 
- Multiple accounts under different names 
- Catfishing with fake IDs

Security must happen before account creation, not after. This is a shift from Glimmr, where verification happened after profile creation.

-------

### Evaluation: YOLOv5

### What YOLOv5 is Good At
YOLOv5 specializes in:
- Object detection
- Real-time identification of objects in images 
- identifying categories (person, car, ID-shaped object, etc.)

### Potential Use Cases in LockIt 
Detecting whether an image contains:
- A person 
- An ID card
- A document 

This helps confirm:
- "Yes, this image appears to contain an ID"

-------
### Limitations for LockIt
YOLOv5 does NOT:
- Verify if the ID is valid
- Confirm that the ID belongs to the person
- Compare facial features between ID and selfie
- Prevent someone from uploading a fake ID
Identifying an ID object does not verify a valid identity. Which that is a major limitation for our security first goal.
-------
## Evaluation: CompreFace 
### What CompreFace is Good At

CompreFace specializes in:
- Facial recognition
- Comparing facial features between two images
- Generating similarity scores between faces 
- Identifying whether two images contain the same person

This directly supports our core need:
- Compare selfie face
- Compare ID face
- Confirm both belong to the same person
-------
### What CompreFace Requires
From prior research:
- Must run via Docker 
- Requires local or cloud deployment
- Requires downlaoding and running the repository 
- Backend must connect to CompreFace service 
- Images are uploaded, then sent to CompreFace, then similarity score returned

So technically we need:
- Docker setup
- API connection from backend to CompreFace 
- Secure handling of ID images
- Storage design for temporary verification images
-------

## Sprint 2 Decision
We leaned toward CompreFace because:
- It directly supports face-to-face comparison
- It aligns with our main objectives (ID + selfie matching)
- It provides measurable similarity scores
- It strengthens security before account activation

YOLOv5 may still be useful for: 
- Detecting ID object presence 
- Possibly validating document shape/layout
- Additional safety features in the future
But alone, it does not satisfy identity verification requirements.

-------
## Technical Debt Identified 
Even thoufh we chose CompreFace directionally, several unresolved questions remain:

### 1) ID Validation Gap
CompreFace verifies faces - It does NOT verify whether an ID is legally valid
Future needs:
- OCR integration?
- Third-party ID validation API?
- Government documentation verification service?

-------

### 2) Pre-Registration Verification Complexity 
We are moving verification before account creation
This introduces:
- Temporary user states(how long, what happens during, what happens after?)
- Partial accounts (are we considering this scenario?)
- Image storage before full user activation (image storage may be a temporary bucket on Supabase but hasn't been tested yet, if it doesn't work what would be our alternatives?)
- Cleanup logic for failed verification
These require additional schema planning.

-------

### 3 Docker Deployment & Infrastructure
CompreFace requires the Docker setup, container management, and secure backend routing. These increases infrastructure complexity and DevOps requirements.

-------

### Performance & Scaling Risk
Facial comparison:
- Is computationally heavy
- Could slow down registration
- Needs testing for concurrency and scaling
These are all future performance considerations

-------
## Why this is important to reference later
This Sprint 2 decision affets:
- Database schema (verification tables)
- Registration flow
- RLS rules
- Backend architecture
- Security policies
- Deployment requirements
If the verification fails later or needs enhancement, we must revisit this decision point.

This section serves as a record of why we chose CompreFace, reminds us of what problems are not fully solved, and a future reference if scaling or compliance issues come up.

## Summary 
YOLOv5 has strong object detections, but weak identity verification. CompreFace has strong face matching, and matches our security goals. For the final direction we are going to pursue CompreFace integration for registration verification. Our technical debt is the ID authenticity validation still not yet solved.
