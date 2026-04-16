## Fall Term 2025
### Milestone 1
See [System Design, User flow](https://github.com/Stormir/cs46x-lock-it/wiki/System-Design#user-flow) 

<br>This milestone establishes our core foundation of the Glimmr by delivering a user experience that enables people to:
- join our community
- manage their accounts
- create and control profiles
- discover and match with others
- exchange messages and pictures with consent
- access essential safety and support tools.

<br>Built around onboarding, community, and discovery, our first milestone prioritizes a functional and safe application while highlighting advanced features like like verification, enhanced suggestions, subscriptions, and trusted contacts. This milestone makes sure that users can move easily from sign up to meaningful connections, while providing clear guidelines, reporting, and feedback options to maintain trust and inform future iterations.

***
## Winter Term 2026
### Milestone 1
From Glimmr to Lock It, our redesigned application introduces a stronger focus on user safety and transparency by:
- Requiring AI-assisted identity verification to confirm user authenticity
- Allowing a selected group of trusted contacts to optionally track a user’s live location during dates
- Encouraging meaningful connections by promoting full profile engagement rather than rapid swiping
- Supporting clearer relationship goals by organizing profiles based on user intentions such as finding romantic partners, 
- Using reporting tickets and post-date surveys to help moderators identify suspicious or unsafe accounts
- Providing location-based safety resources relevant to the user’s area

<br>Following a team member’s departure early in the Winter term, the remaining team reassessed the project scope and refined our application goals. Renaming the platform to Lock It reflects this refreshed direction and renewed commitment to building a safer, more purposeful user experience.<br>

### Milestone 2
Lock it has began official development to implement a functioning UI for:
- The landing page
  - Sign in functions including:
    - 2FA sent to email
    - forgot password reset links 
  - Sign up functions including:
    - 2FA sent to email
    - Walk through prompt to set up profiles
- Initial Home page after logging in
  - Displays match profiles with the addition of hamburger menu for additional settings and a bottom 

### Milestone 3
Our team has successfully connected the CompreFace AI verification service to Supabase. The implemented Edge Functions are now communicating correctly between the two systems. To confirm full functionality, the team will create test profiles with image uploads to verify that the system successfully performs identity verification using a live image.
  
***
## Spring Term 2026
### Milestone 1
This milestone focuses on completing the core functionality of the Lock It application by implementing a full user flow from authentication to matching. The team will:
- Complete user authentication flow:
  - Sign up, login, and forgot password/reset
  - Ensure user data is stored correctly in Supabase
- Build core navigation and UI structure:
  - Home (swipe page)
  - Matches page (basic)
  - Settings page (placeholder)
  - Bottom navigation bar and hamburger menu
- Implement matching experience:
  - Swipe system (Go back, Like, Skip, Super Like)
  - Store interactions in database
  - Detect mutual matches
  - Display matches on a basic matches page

<br>This milestone ensures that users can move from account creation to interaction and matching, forming the foundation of the application.

### Milestone 2
This milestone focuses on implementing and testing AI-based facial verification using CompreFace and AWS. The team worked on:
- Deploying CompreFace remotely using AWS
- Connecting CompreFace with Supabase (image storage + API flow)
- Building the verification pipeline:
  - Capture/upload image
  - Send to CompreFace
  - Receive verification result
- Implementing Edge Functions for:
  - Image upload
  - API communication
  - Returning verification results
- Debugging:
  - API routes
  - Environment variables (keys, secrets)
  - Connection issues across environments

<br>While partial integration was achieved, the system faced ongoing challenges with reliability and connectivity.

### Milestone 3
Following continued challenges with AI verification, the team made the decision to pause further development of this feature (see D5) in order to prioritize overall project completion.

<br>This milestone focuses on:
- Stabilizing core features:
  - Ensuring swipe system works correctly
  - Verifying match detection and display
  - Fixing database-related issues
- Expanding safety features:
  - Reporting system for unsafe users/experiences
  - Initial groundwork for trusted contacts
- Improving user experience:
  - Refining UI for swipe and matches pages
  - Ensuring smooth navigation between pages
- Maintaining team progress:
  - Updating Wiki documentation
  - Keeping project task board up to date

<br>This milestone ensures the team delivers a complete and functional application within the given timeframe, even if advanced features like AI verification are deferred for future iterations.

***
