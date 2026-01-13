1. [System Components](#system-components)
1. [User Flow](#user-flow)

***

# System Components
Glimmr is intended to be implemented as both a PWA (Progressive Web Application) and Mobile application using a client back end model. The front end will handle all user interactions while back end services are provided by Supabase. Our system will be composed of several parts:
- Frontend (Client)
- Authentication & Authorization
- Database
- Media Storage

<img width="825" height="477" alt="image" src="https://github.com/user-attachments/assets/8fe48a8c-eff0-4ab9-bde5-37a5316d5e61" />
<br> Fig 2.User Story Map, Fall 2025

## Main Components

### Front End
- Technologies: React, TypeScript, Vite, GitHub Pages  
- Responsibilities: User-facing app for account management and user interaction; responsive and accessible  
- Interactions: Serves the user and communicates with Supabase services (Auth, Database, Storage, Realtime) using the Supabase JS client


### Back End (BaaS)
- Technologies: Supabase (Auth, Database, Storage, Edge Functions, Realtime)  
- Responsibilities: Authentication, session management, persistence, and business logic (via Edge Functions as needed)  
- Interactions: Serves data to the frontend through the Supabase JS client and enforces identity + access controls


### Database
- Technologies: Supabase PostgreSQL  
- Responsibilities: Data storage, retrieval, integrity, and security  
- Interactions: Accessed through Supabase Auth + policy-controlled queries (Row-Level Security)


### Messaging
- Technologies: Supabase Realtime  
- Responsibilities: Realtime messaging and event updates  
- Interactions: Frontend subscribes to Realtime channels; Supabase broadcasts changes/events to clients


### Image Storage
- Technologies: Supabase Storage  
- Responsibilities: Secure image upload, storage, and retrieval (AI integration is a stretch goal)  
- Interactions: Frontend uploads/downloads via Supabase storage APIs


### Hosting
- Technologies: GitHub Pages (frontend), Supabase (backend services, DB, storage)  
- Responsibilities: Deployment and hosting platform  
- Interactions: n/a

# User Flow

<img width="914" height="492" alt="image" src="https://github.com/user-attachments/assets/ee76324b-1926-4068-b8d2-d6669b6947cc" />
<br> Fig 2.User Story Map by Ellie Frost, Fall 2025

### Manage  Your Account
Goal: identity, session, settings, verification, subscription, deletion.
- Flow: Landing -> Sign In/Register -> Supabase Auth issues session -> `useSession()` gates UI (Landing vs Home).
- Settings: update user metadata (name, 2FA flag, preferences toggles), verify account steps, manage subscription (stretch), delete account (confirmed + reauth).
- Safety: Post-Date Survey modal on Home; “No” routes user into Report flow.


### Manage Profile(s) / Find Matches
Goal: create and maintain channel-specific profiles + preferences used for discovery.
- Channels: Dating / Friendship / Casual; no cross-channel profile exposure.
- Flow: Edit Profile -> save to DB + media to Storage -> Preview Profile is live
- Preferences: stored constraints drive which profiles are returned during browsing (filters like age/height/distance, etc.).


###  Message Matches
Goal: view matches, message in real time, apply safety controls.
- Flow: mutual like creates Match -> Matches list shows cards -> Messages list shows latest previews -> Chat loads thread.
- Safety: Block/Report/Unmatch insert a safety record + update match state -> conversation hidden + communication restricted.


### Get Support
Goal: community guidelines, reporting, resources, and feedback.
- Community: static content + Report entry point.
- Report/Feedback: validated forms insert into Supabase tables.
- Resources: curated list of articles/links + optional searchable list; Article page reads content or links out.
