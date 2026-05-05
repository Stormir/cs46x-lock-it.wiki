# Technical Debt & Future Work

## Guide
1. [Fall Term 2024 Overview](#fall-term-2024-overview)
2. [Data Initialization Strategy](#a-data-initialization-strategy)
3. [Email Updates](#b-email-updates)
4. [Account Deletion Strategy](#c-account-deletion-strategy)
5. [Deferred Features](#d-deferred-features)
6. [Winter Term 2024: AI Verification Direction](#winter-term-2024-ai-verification-direction)
7. [Evaluation: YOLOv5](#evaluation-yolov5)
8. [Evaluation: CompreFace](#evaluation-compreface)
9. [Sprint 2 Decision](#sprint-2-decision)
10. [Technical Debt Identified](#technical-debt-identified)
11. [Summary](#summary)
12. [Spring Term 2026: Sprint 2 Summary](#spring-term-2026-sprint-2-summary)
---

# Fall Term 2024

## Fall Term 2024 Overview

### Purpose
This section documents **intentional technical debt decisions made during Sprint 1.** These choices were made to prioritize **stability, safety, and delivery of core “Manage Account” functionality** while avoiding premature complexity.  

Technical debt here is **not accidental** — it is tracked, justified, and meant to be revisited later.

---

## A. Data Initialization Strategy

### Decision (Sprint 1)
Use a **database trigger** to create default rows for new users.

### Why
- Guarantees required rows (`accounts`, `notification_prefs`, `verification_status`) exist  
- Prevents missing-row bugs and frontend race conditions  
- Avoids scattering “create row if missing” logic throughout the codebase  

### Tradeoff / Technical Debt
- Adds database-level logic developers must understand  
- Triggers can be harder to debug than client-side logic  

### Future Change
- Could be replaced with backend services or server APIs  
- Trigger logic should be documented and tested as the schema evolves  

---

## B. Email Updates

### Decision (Sprint 1)
- Allow users to update email using **Supabase Auth**  
- Reuse verification messaging  
- Restrict unverified users to **settings-only access**  

### Why
- Email management is a core user account feature  
- Verification already exists during signup  
- Avoids postponing an essential feature  

### Tradeoff / Technical Debt
- Additional UI states (pending verification)  
- Requires careful routing and messaging  

### Future Change
- Verification may integrate with:
  - Photo ID verification  
  - Background checks  
- Additional safeguards may include:
  - Recent login requirements  
  - Audit logs  

---

## C. Account Deletion Strategy

### Decision (Sprint 1)
Use **soft delete** for account deletion.  
Accounts are marked deleted with a timestamp and the user is signed out.

### Why
- Prevents irreversible data loss during early development  
- Avoids complex cascading deletes  
- Safer for testing environments  

### Tradeoff / Technical Debt
- Deleted data still exists in the database  
- Requires consistent filtering and RLS enforcement  

### Future Change
- Scheduled **hard-delete cleanup jobs**  
- **Grace period recovery**  
- **GDPR-style permanent deletion**  

---

## D. Deferred Features

Deferred in Sprint 1:
- Photo ID verification  
- Background checks  
- Subscription management  
- Push notification delivery  

### Why
These features require additional:
- Services  
- Workflows  
- Policies  

Stubbing them allows UI and data models to stabilize early.

### Future Change
- Verification pipelines with admin review  
- Push notification infrastructure  
- Expanded notification preference systems  

---

# Winter Term 2024

## Winter Term 2024: AI Verification Direction

### Decision Context
During Winter term, a team member departure caused a shift in project direction. The team pivoted toward a **safety-centered application utilizing AI facial verification**.  

Within this sprint, we evaluated two AI approaches:

- **YOLOv5** — object detection model  
- **CompreFace** — facial recognition system  

This decision impacts one of LockIt's primary objectives:

> **Security before account creation**

Users must be verified before being allowed to create an account.

---

## Main Objective of LockIt (AI Verification)

Before allowing a user to register, the system must:
1. Upload a valid ID  
   - Driver's License  
   - Passport  
   - School ID  
2. Confirm the uploaded document is an ID  
3. Take a **live selfie**  
4. Compare the selfie to the face on the ID  
5. Confirm both belong to the same person  

### This Prevents
- Fake identities  
- Multiple accounts  
- Catfishing  

This represents a shift from **Glimmr**, where verification happened after account creation.

---

## Evaluation: YOLOv5

### What YOLOv5 Is Good At
YOLOv5 specializes in:
- Object detection  
- Real-time image recognition  
- Identifying image categories  

Examples:
- Person  
- ID-shaped object  
- Documents  

### Potential LockIt Use
Detect whether an image contains:
- A person  
- An ID card  
- A document  

This confirms:
> "This image likely contains an ID."

### Limitations for LockIt
YOLOv5 **cannot**:
- Verify if the ID is legitimate  
- Confirm the ID belongs to the user  
- Compare facial features  
- Prevent fake IDs  

Detecting an ID object **does not verify identity**, which is a major limitation for a security-first system.

---

## Evaluation: CompreFace

### What CompreFace Is Good At
CompreFace specializes in:
- Facial recognition  
- Face-to-face comparison  
- Similarity scoring  
- Identifying whether two images contain the same person  

This directly supports:
- Comparing the **selfie face**  
- Comparing the **ID face**  
- Confirming both belong to the same person  

### What CompreFace Requires
Based on prior research:
- Must run via **Docker**  
- Requires local or cloud deployment  
- Backend must connect to the CompreFace API  
- Images are uploaded → analyzed → similarity score returned  

Infrastructure requirements:
- Docker setup  
- Backend API integration  
- Secure image storage  
- Temporary storage for verification images  

---

## Sprint 2 Decision

We leaned toward **CompreFace** because:
- It directly supports **face comparison**  
- Aligns with **ID + selfie verification**  
- Provides measurable similarity scores  
- Strengthens security before account activation  

YOLOv5 may still be useful for:
- Detecting the presence of ID documents  
- Additional safety features later  

However, **YOLOv5 alone does not satisfy identity verification requirements.**

---

## Technical Debt Identified

Even though we selected CompreFace directionally, several questions remain.

### 1. ID Validation Gap
CompreFace verifies **faces**, not **ID authenticity**.

Future possibilities:
- OCR integration  
- Third-party ID verification APIs  
- Government document verification services  

---

### 2. Pre-Registration Verification Complexity
Verification before account creation introduces:
- Temporary user states  
- Partial account scenarios  
- Image storage before user activation  
- Cleanup logic for failed verification  

These require additional **schema planning**.

---

### 3. Docker Deployment & Infrastructure
CompreFace requires:
- Docker containers  
- Container orchestration  
- Secure backend routing  

This increases infrastructure complexity and DevOps requirements.

---

### 4. Performance & Scaling Risk
Facial comparison is:
- Computationally heavy  
- Potentially slower during registration  

Future work includes:
- Concurrency testing  
- Performance benchmarking  
- Scaling strategies  

---

## Summary

- **YOLOv5**
  - Strong object detection  
  - Weak identity verification  

- **CompreFace**
  - Strong facial comparison  
  - Aligns with LockIt's security goals  

### Final Direction
LockIt will pursue **CompreFace integration for registration verification.**

### Remaining Technical Debt
> **ID authenticity validation is not yet solved.**

---

# Spring Term 2026

## Spring Term 2026: Sprint 2 Summary

### Overview
Sprint 2 focused on prioritizing core functionality under strict time constraints (less than three weeks remaining). The team aligned on completing essential features that support LockIt’s primary goal of **user safety**, while deferring more complex or non-critical functionality.

---

### Key Focus Areas
- Core navigation and page structure
- Profile and authentication flow stability
- AI verification improvements (camera + performance)
- Location sharing (initial implementation)

---

### Location Sharing Direction
Location sharing was identified as a critical safety feature. The goal for this sprint was to implement a **basic, reliable version** that allows users to share their live location with trusted users.

Due to time constraints, the team prioritized:
- Enabling live location viewing
- Ensuring compatibility across devices
- Establishing a foundation for future expansion :contentReference[oaicite:0]{index=0}  

More advanced functionality such as:
- Push notifications  
- Time-based sharing  
- Full date tracking  

was intentionally deferred.

---

### Tradeoffs & Constraints
- Messaging features were paused to prioritize safety features  
- Location sharing scope was reduced to core functionality  
- Some UI components were implemented as placeholders  
- Performance issues (e.g., camera verification delays) still require optimization  

---

### Progress Made
- Camera functionality successfully implemented and merged  
- Profile system connected to Supabase with RLS policies  
- Navigation structure (Home, Matches, Settings) established  
- Initial UI/UX wireframes for location tracking and date tracking created  
- Database groundwork for matching and interactions started  

---

### Technical Debt Introduced
- Simplified location sharing without full feature set  
- Incomplete trusted contact and date tracking logic  
- Limited performance optimization for AI verification  
- Deferred messaging and notification systems  

---

### Next Steps / Future Work
- Expand location sharing (notifications, time limits, permissions)  
- Complete trusted contact workflows  
- Improve AI verification speed and reliability  
- Resume messaging system implementation  
- Replace placeholder UI components with full features  

---

### Summary
Sprint 2 emphasized **delivering core safety functionality over feature completeness**. By narrowing scope, the team ensured meaningful progress while accepting technical debt in advanced features to be addressed in future iterations.