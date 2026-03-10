## User Experience
1. [Q1: Separate Channels for Dating and Hookups](#q1-how-will-separate-channels-for-dating-and-hookups-work)
1. [Q2: Sharing Location With Trusted Contacts](#q2-how-do-users-share-location-to-trusted-contacts)

## Development
1. [Q1: Detecting Inappropriate Images](#q1-how-will-the-app-detect-inappropriate-images)
1. [Q2: Image Verification Process](#q2-how-will-image-verification-work)
1. [Q3: Search Algorithm](#q3-how-does-your-search-algorithm-work)

***

## User Experience

### Q1 How will separate channels for dating and hookups work?
Users will have the option to create different profiles for different purposes. Rather than having to sift through hundreds of profiles filled with users whose intentions may not align with their own, they will only be shown users who opt in to the same channels. At this time, we plan to support dating and hookups. We may add a channel for finding friends if interest warrants it. The dating channel will focus on romantic relationships, and the hookup channel will focus on casual sexual relationships (e.g., friends with benefits). The friend channel, if implemented, will focus on platonic relationships. Channels and profiles will be completely independent.

### Q2 How do users share location to trusted contacts?
Users can add trusted contacts via a setting in the app. When going on dates, they can share their location with the click of a button to let their trusted contacts know where they are. Trusted contacts will have access to live location tracking, including basic information regarding the other user (i.e., name and photo). Users may also opt in to a notification during their date that will prompt them to send a live confirmation on how their date is going.

<img width="611" height="312" alt="Image" src="https://github.com/user-attachments/assets/9a192020-2e00-41f3-8cde-962dd8b358b2" />
<br>Figure 1. Glimmr (former name) UI mock for trusted contact notification. Created by C. Kaye Dela Chica

## Development

### Q1 How will the app detect inappropriate images?
Using an open-source AI vision tool, such as YOLOv5, our team intends to use image detection to flag inappropriate images in chats. (In order to comply with standards of academic decorum, the actual image sent during the demo may not be explicit.) In the case the image is flagged, the app will blur the preview and prompt the user for consent.

### Q2 How will image verification work?
When users upload images to their profiles, said images will be checked against their photo ID or other form of visual proof of identity submitted earlier using an open-source AI vision tool. We will also experiment with open-source facial recognition software (such as Exadel). If verification fails, the image will not be added to their profile. This process should err on the side of permissiveness to avoid user frustration. Profiles must include at least one image that clearly depicts the person who owns the account. This must be the first image displayed when viewing their profile.

### Q3 How does your search algorithm work?
We will define a robust filtering system that applies the preferences set by the user. They will have the option to set filters for criteria such as age, distance, gender, height, sexuality, race/ethnicity, and many more. Profiles that match those criteria may be sorted by scalar criteria such as distance or randomized.
