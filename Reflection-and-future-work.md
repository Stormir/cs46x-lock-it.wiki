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
