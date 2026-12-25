# Publishing
Fortnite 44.10. Checked by Claude and Gemini 2026-12-25. Written from Epic's sources only.

## Start here

1. Open the Publishing Report in UEFN and clear every point.
2. Launch a session or push, then check that memory is under 300 MiB.
3. Make a private version and test it on a console and a phone.
4. Prepare the pictures early: landscape thumbnail, portrait thumbnails and logo are required.
5. Fill in the IARC questionnaire honestly and choose the right genre.
6. If the island saves data, only add new fields with default values.
7. Avoid rolling back an island with saved data: it erases the data of its players.

## Before you publish

### [PUB-001] Publishing happens in the Creator Portal
**Fact:** UEFN prepares and uploads the island. Texts, pictures, rating, visibility and the review are handled in the Creator Portal.
**Source:** https://dev.epicgames.com/documentation/fortnite/publishing-projects-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [PUB-002] You must be 18 or older to publish
**Fact:** Epic's publishing page says so.
**Source:** https://dev.epicgames.com/documentation/fortnite/publishing-projects-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [PUB-003] The Publishing Report collects all problems
**Fact:** This panel in UEFN (since 41.00) checks your project against the list of requirements before you upload.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/41-00-fortnite-ecosystem-updates-and-release-notes (41.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [PUB-004] Memory decides whether you can submit
**Fact:** Only a private version that passed the memory check can be submitted. The limit is 300 MiB. An orange warning on the version means that a memory calculation is missing.
**Source:** https://dev.epicgames.com/documentation/fortnite/visibility-screen-in-fortnite, https://dev.epicgames.com/documentation/fortnite/memory-management-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [PUB-005] An upload may be up to 4 GB
**Fact:** The limit doubled in 44.10.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-10-fortnite-ecosystem-updates-and-release-notes (44.10)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [PUB-006] Experimental features block publishing
**Fact:** Epic's notes say that islands with experimental features cannot be published. Beta features can.
**Do:** Check the label of each feature before you design around it.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-00-fortnite-ecosystem-updates-and-release-notes (44.00), https://dev.epicgames.com/documentation/en-us/fortnite/40-20-fortnite-ecosystem-updates-and-release-notes (40.20)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [PUB-007] Overrides that are not allowed stop an update
**Fact:** They were warnings before and have been errors since 41.00 for new or updated islands. Islands that are already live stay up.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/41-00-fortnite-ecosystem-updates-and-release-notes (41.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [PUB-008] Content Pre-Checks warn early
**Fact:** Since 42.30 the editor marks assets that may break content rules. The marks are hints and stop nothing; the real review comes with the submission.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/42-30-fortnite-ecosystem-updates-and-release-notes (42.30)
**API 44.10:** not an API name
**Label:** official, not tested by us

## Private versions and playtests

### [PUB-009] A private version is an unreviewed build
**Fact:** It gets a code of its own, for tests on other platforms and consoles. Epic's page says that only you can use this code.
**Source:** https://dev.epicgames.com/documentation/fortnite/visibility-screen-in-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [PUB-010] Launch Memory Calculation also makes a private version
**Fact:** The dialog asks you to upload one, and you can add a description. Upload to Private Version in the Project menu makes one for tests.
**Source:** https://dev.epicgames.com/documentation/fortnite/memory-management-in-unreal-editor-for-fortnite, https://dev.epicgames.com/documentation/fortnite/publishing-projects-in-unreal-editor-for-fortnite, https://dev.epicgames.com/documentation/en-us/fortnite/user-interface-reference-for-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [PUB-011] A playtest gives testers their own code
**Fact:** On the publishing page, the Playtests tab makes a playtest from a private version, and that gives a playtest code.
**Source:** https://dev.epicgames.com/documentation/fortnite/publishing-page-features-in-fortnite-creative
**API 44.10:** not an API name
**Label:** official, not tested by us

### [PUB-012] A new release starts from a private version
**Fact:** After a fix you upload a new private version and make a new release from it.
**Source:** https://dev.epicgames.com/documentation/fortnite/visibility-screen-in-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

## Release and visibility

### [PUB-013] Listed or unlisted
**Fact:** A listed island can appear in Discover, in search and on your profile. An unlisted one is found only by its code.
**Source:** https://dev.epicgames.com/documentation/fortnite/visibility-screen-in-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [PUB-014] Three ways to go live
**Fact:** Publish automatically after the review, at a set date and time, or by hand later. A release that waits for you is in the Unpublished list.
**Source:** https://dev.epicgames.com/documentation/fortnite/schedule-publishing-in-fortnite, https://dev.epicgames.com/documentation/fortnite/visibility-screen-in-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [PUB-015] A schedule has limits
**Fact:** A new island needs at least 24 hours before its time, and 90 days is the most. After approval you can still change it at any time, but the new time must be at least 30 minutes away.
**Source:** https://dev.epicgames.com/documentation/fortnite/schedule-publishing-in-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [PUB-016] Publish Now cancels a schedule
**Fact:** If you publish another approved version by hand, it goes live at once and the planned release is canceled.
**Source:** https://dev.epicgames.com/documentation/fortnite/schedule-publishing-in-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [PUB-017] One version is live per island code
**Fact:** A new release replaces the old one, which moves to the Unpublished list.
**Source:** https://dev.epicgames.com/documentation/fortnite/publishing-page-features-in-fortnite-creative
**API 44.10:** not an API name
**Label:** official, not tested by us

### [PUB-018] Not every team role can publish
**Fact:** Owner, Administrator and Publisher can change the listing. A Collaborator cannot.
**Source:** https://dev.epicgames.com/documentation/fortnite/project-navigation-menu-in-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [PUB-019] A rejected update does not touch the live island
**Fact:** The last approved release stays up. You get an email with a link, and the information icon on the Releases screen opens the report.
**Source:** https://dev.epicgames.com/documentation/fortnite/visibility-screen-in-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [PUB-020] Rejections come with proof
**Fact:** Since 43.00 the explanation can hold a gameplay video, the picture or the sound that caused it. Since 44.10 you can rate the explanation; that does not change the decision.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/43-00-fortnite-ecosystem-updates-and-release-notes (43.00), https://dev.epicgames.com/documentation/en-us/fortnite/44-10-fortnite-ecosystem-updates-and-release-notes (44.10)
**API 44.10:** not an API name
**Label:** official, not tested by us

## Updates, saved data and rollbacks

### [PUB-021] Epic checks saved data before an update
**Fact:** If the live island saves data with Verse, the new release is compared with it. An incompatible change stops the release. The check can take several minutes.
**Source:** https://dev.epicgames.com/documentation/fortnite/visibility-screen-in-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [PUB-022] Only add to saved classes
**Fact:** After an island is public, the safe change is a new field with a default value in a persistable class.
**Source:** https://dev.epicgames.com/documentation/fortnite/visibility-screen-in-fortnite, https://dev.epicgames.com/documentation/fortnite/using-persistable-data-in-verse
**API 44.10:** not an API name
**Label:** official, not tested by us

### [PUB-023] A rollback erases saved data
**Fact:** Going back to an earlier version in the Creator Portal resets the saved data of everyone who plays that version. Epic has no way to tell the players.
**Do:** Repair the problem with a new release instead. Use a rollback only when the island saves nothing important.
**Source:** https://dev.epicgames.com/documentation/fortnite/using-persistable-data-in-verse
**API 44.10:** not an API name
**Label:** official, not tested by us

## Pictures and video

### [PUB-024] Three kinds of picture are required
**Fact:** Since October 22, 2026 you need portrait thumbnails, a landscape thumbnail and a logo to publish or update an island.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/42-40-fortnite-ecosystem-updates-and-release-notes (42.40)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [PUB-025] The set has four new parts
**Fact:** A gameplay video for the details page, two portrait thumbnails (one with art and logo, one with art only), an art-only landscape thumbnail, and the island name as a logo on a transparent background.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/42-40-fortnite-ecosystem-updates-and-release-notes (42.40)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [PUB-026] Landscape thumbnails are at least 1920 x 1080
**Fact:** The form is 16:9 and the file may have up to 5 MB. Our sources do not give sizes for the portrait pictures, the logo or the video.
**Do:** Look up Epic's page on making thumbnails and videos before you draw.
**Source:** https://dev.epicgames.com/documentation/fortnite/thumbnail-image-policies
**API 44.10:** not an API name
**Label:** official, not tested by us

### [PUB-027] No blood and no guns at heads
**Fact:** Thumbnails must suit everyone. Not allowed are blood of any kind, crosshairs on a head, a gun pointed at a head or at the viewer, sexualized pictures and strong horror.
**Source:** https://dev.epicgames.com/documentation/fortnite/thumbnail-image-policies
**API 44.10:** not an API name
**Label:** official, not tested by us

### [PUB-028] No money, no XP
**Fact:** Do not show or name V-Bucks, real money, coins like Fortnite's, XP, leveling up, or words such as AFK.
**Source:** https://dev.epicgames.com/documentation/fortnite/thumbnail-image-policies
**API 44.10:** not an API name
**Label:** official, not tested by us

### [PUB-029] Show what is in the game
**Fact:** Weapons and devices in the picture must exist in the island and be usable. Do not show buttons of one platform.
**Source:** https://dev.epicgames.com/documentation/fortnite/thumbnail-image-policies
**API 44.10:** not an API name
**Label:** official, not tested by us

### [PUB-030] No photos of real people and no borrowed art
**Fact:** Photos of real people are not allowed. Do not use Epic's logo, product names or key art, or the picture of another developer.
**Source:** https://dev.epicgames.com/documentation/fortnite/thumbnail-image-policies
**API 44.10:** not an API name
**Label:** official, not tested by us

### [PUB-031] One picture per island
**Fact:** Several copies of an island with the same or a very similar thumbnail count as spam.
**Source:** https://dev.epicgames.com/documentation/fortnite/thumbnail-image-policies
**API 44.10:** not an API name
**Label:** official, not tested by us

### [PUB-032] The project picture can be set in the project
**Fact:** Since 44.00 Project Settings has a thumbnail for the project.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/44-00-fortnite-ecosystem-updates-and-release-notes (44.00)
**API 44.10:** not an API name
**Label:** official, not tested by us

## Rating, genre and numbers

### [PUB-033] The age rating is part of publishing
**Fact:** The IARC questionnaire is a step inside the Creator Portal since 42.40, before the review. Answer it again when an update changes your answers.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/42-40-fortnite-ecosystem-updates-and-release-notes (42.40)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [PUB-034] Epic can change your genre
**Fact:** If the genre does not fit the content, Epic may set another one. You can change it again after 30 days.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/43-10-fortnite-ecosystem-updates-and-release-notes (43.10), https://dev.epicgames.com/documentation/fortnite/publishing-page-features-in-fortnite-creative
**API 44.10:** not an API name
**Label:** official, not tested by us

### [PUB-035] Name bought content
**Fact:** The publishing step has a place for credits of content from others that you bought and used.
**Source:** https://dev.epicgames.com/documentation/fortnite/publishing-projects-in-unreal-editor-for-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [PUB-036] Benchmarks show how you compare
**Fact:** Creator Portal charts can show goals from top islands of your genre: click rate, 5-minute bounce rate, session length, and how many come back after 1 and 7 days.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/42-30-fortnite-ecosystem-updates-and-release-notes (42.30)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [PUB-037] Watch crashes after each release
**Fact:** Projects > Technical shows crashes, hitches and server load, with a mark at each version.
**Source:** https://dev.epicgames.com/documentation/en-us/fortnite/43-00-fortnite-ecosystem-updates-and-release-notes (43.00)
**API 44.10:** not an API name
**Label:** official, not tested by us
