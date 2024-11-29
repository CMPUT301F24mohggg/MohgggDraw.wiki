### Meeting #4?
**Main Goals:**
- Storyboard: add the complete user stories (around 48 story) to the right repo ([MohgggDraw](https://github.com/CMPUT301F24mohggg/MohgggDraw) rather than [CMPUT301F24mohggg](https://github.com/CMPUT301F24mohggg/CMPUT301F24mohggg))
- UI Mockup: Update the UI mockup to match the project requirement (add description to important screens and add the corresponding story points to each screen) 
- Unit Test Case: Based on lab 8, try to implement the workflow from github for it to check for us

**Takeaways:**
- The new project deadline is on Nov 8th!
- Make sure to double check the work every time!
- The task is only done if it had unit test case!

**Works Assigned:**
- Mehmood and Justin will make sure to update the correct backlog to match with the description and everyone will double check it!
- Quoc and Yash will update the UI mock up before the next meeting

***
### Meeting #5

**Main Goals:**
Certainly, here is the continuation in the requested format:

- **US 01.02.01, US 01.02.02, US 01.07.01**:
  - Implement an onboarding process where users can register, provide personal information, and be identified by their device, avoiding the need for username and password authentication.

- **US 01.06.01, US 01.06.02**:
  - Display event details after scanning a QR code and allow users to sign up for events through this method.

- **US 01.01.01, US 02.06.01**:
  - Separate the display of events into those users have officially registered for and those where they are on the waiting list.

- **US 02.02.01, US 02.06.01**:
  - Create an organizer's dashboard showing the list of created events and waiting lists for each event.

- **US 01.06.02**:
  - Ensure users only see the "Join Event" page after scanning the QR code to maintain controlled access.

- **US 01.08.01, US 02.02.03**:
  - Restrict event joining for users who deny geolocation access and enable organizers to set geolocation as a requirement for their events.

- **US 01.04.01, US 01.04.02, US 02.07.01**:
  - Implement push notifications for entrants, informing them of their lottery outcomes and keeping them updated on event statuses.

- **US 01.01.02, US 01.05.03**:
  - Provide entrants with the ability to leave events, whether they are on a waiting list or have been selected for participation.

- **US 01.03.01, US 01.03.02**:
  - Add profile page functionality for uploading and removing profile pictures.

- **US 02.06.04, US 02.05.03**:
  - Equip organizers with tools to remove unresponsive entrants and reselect from the waiting list as necessary.

- **US 02.06.04**:
  - Include a "Delete" button on organizer tabs, excluding the waiting list tab, for efficient entrant management.

- **US 02.02.02**:
  - Provide a map feature for organizers to view the location data of entrants before and after the event's lottery deadline.

- **US 02.07.01**:
  - Enable organizers to customize notification titles and descriptions to personalize communication with entrants.

- **US 02.01.03**:
  - Design a facility profile editing screen for organizers that mirrors the functionality of the entrant profile page.

- **US 03.01.01**:
  - Include a feature for administrators to remove events as needed.

- **US 03.05.01, US 03.04.01**:
  - Develop a view for administrators to browse user profiles, facilities, and events for oversight and management.


**Takeaways:**
- at least 1 test case/ticket
- When you sign up as organizer, you will be prompt "Do you want to be an organizer or not?" -> adding new facility
- Facility have events, organizer have facility 1:1
- Only show the events that is scan QR through app's camera only
- If decline access to join event when prompt geo location => then user can't/don't join that event
- Two different kind of "leave event", one for the waiting list and one for the events that you been selected.

- Ensure the UI remains consistent with the planned mockups and design standards.
- Maintain clear and thorough documentation at the top and across all files and include tests for user stories.

**Improvement Needed:**
- UI enhancements to match design standards and improve user experience.
- Follow established coding conventions throughout the development.
- Ensure robust testing for all user stories for reliability and quality assurance.

**Works Assigned:**
- **Jschen**: Implement QR generation and event scanning functionality.
- **Ydadiala**: Work on user onboarding, device ID verification, and role determination.
- **Emasuda**: Develop the event page structure, including the waiting list and joined events view.
- **Mehmood3**: Create the organizer’s page for event creation, including events' customization options.
- **Harmana**: Upload and update profile page.
- **Qdinh**: Implement in-app notification, push notification, and option to opt out of push notification.

- **Everyone**: 
  - Implement the log table and test cases for each user story. => Excel sheet!
  -  Document each file, generate UML diagrams, and add explanatory notes.


***
### Meeting #6
### Main Goals:
1. **Enhance Usability and Navigation**: Update interface layouts, refine user flows (e.g., automatic redirection to the main create page after creating an event), and disable unused profile buttons to streamline user experience.
2. **Develop and Refine User Stories**: Expand and clarify user stories to ensure complete, consistent coverage of user needs, roles, and interactions.
3. **Profile and Image Functionality**: Simplify profile management by greying out placeholders for images and disabling certain actions.
4. **Project Documentation and Visuals**: Provide UML diagrams with detailed comments on functions, include introductory descriptions in files, and create a backlog for easier project tracking.
5. **Testing and Release**: Perform 1 UI test per user story, complete UI testing, and prepare for an app release to deliver a polished, reliable product.

### Takeaway:
This iteration will primarily focus on refining user experience, improving app navigation, and ensuring all features are thoroughly documented and tested. By updating the user stories, we will achieve greater alignment with user needs, and rigorous testing will support a stable, release-ready application.

### Work Assigned:

1. **User Interface and Navigation (qdinh, ydadiala)**:
   - Convert brief layout descriptions to detailed paragraphs.
   - Implement automatic redirection to the main creation page after a user creates an event.
   - Grey out unused image placeholders and disable profile buttons as per the requirements.

2. **User Story and Backlog Updates (everyone)**:
   - Review and update existing user stories, correcting omissions and clarifying goals.
   - Collaborate with other team members to ensure consistency in user story scope and functionality.
   - Update the project backlog to reflect current and upcoming tasks.

3. **Profile and Notification Functionality (harmanna, ydadiala)**:
   - Implement changes to profile functionality, focusing on optional and dynamic image handling.
   - Ensure notifications function accurately for entrants and organizers (e.g., opting in/out, joining waitlists, receiving updates).
   - Handle UI interactions for entrants responding to event invitations and waitlist notifications.

4. **Documentation and UML Diagrams (harmana, mehmood3)**:
   - Add introductory descriptions at the top of each file, explaining purpose and key functionality.
   - Generate UML diagrams with function-level comments to improve code understanding for future team members or collaborators.

5. **Testing (everyone)**:
   - Create and implement one UI test per user story, focusing on essential actions for each role (entrant, organizer, admin).
   - Conduct comprehensive UI testing to validate the app’s visual and functional consistency, documenting any issues and fixes required.

6. **Release Preparation and Administration (qdinh, ydadiala)**:
   - Organize the app’s release, ensuring all features are operational and documented.
   - Review user stories and tests to confirm functionality aligns with project requirements.
   - Coordinate final testing with the team to verify that the app is release-ready.

### Final Tickets for Completion:

#### Entrant User Stories:
- **Join/Leave Waitlist** (US 01.01.01, US 01.01.02)
- **Profile Updates and Notifications** (US 01.02.01 - US 01.04.03)
- **Event Sign-up via QR Code** (US 01.06.01, US 01.06.02)

#### Organizer User Stories:
- **Event Creation and Entrant Management** (US 02.01.01 - US 02.07.03)
- **Geolocation Requirement** (US 02.02.03)
  
#### Admin User Stories:
- **Event and Profile Management** (US 03.01.01 - US 03.07.01)


***

### Meeting 7: [Discord]

**Main Goals:**
- Mention the deadline for project milestones.
- Establish a buddy system to pair up team members.

**Gameplan:**
- Ensure each member completes 2 tickets by the end of this week.
- Finish the functionality by Friday, 29th November.
- Double-check the UML diagram with the TA later.

**Takeaways:**
- Agreed to complete tickets and verify UML with the TA.
- Set the goal for project functionality completion by the end of November.

**Improvement needed:**
- Review UI updates for clarity.
- Ensure the backend and database are properly integrated.

**Works Assigned:**

**Emasuda and Mehmood3:**
- Both have midterms on either Tuesday or Thursday.
- Plan to work on map-related tickets and need to contact Yash to add user location data to the database.
- Work on a total of 8 tickets; Masuda is focusing on backend work, while Zoro is focusing on UI.
- Tickets assigned:
  - US 02.02.02: Map view for entrants' locations.
  - US 02.05.02: Sampling attendees for event registration.
  - US 02.05.03: Drawing replacement applicants.
  - US 02.06.01: Viewing a list of chosen entrants invited to apply.
  - US 02.06.02: Viewing a list of canceled entrants.
  - US 02.06.03: Final list of enrolled entrants.
  - US 02.06.04: Canceling entrants who did not sign up.
  - US 03.01.01: Removing events (admin task).
  - US 03.04.01: Browsing events (admin task).

**Ydadiala:**
- Tasked with adding user location when creating new user entries and confirmed this with Masuda.
- Needs 2-3 days to understand the code fully, then consult Mannat and Justin for UI guidance.
- Responsible for explaining how the sign-up homepage/bottom navigation bar adapts to different user types.
- Mainly working on the admin page.
- Tickets assigned:
  - US 03.01.01: Removing events.
  - US 03.02.01: Removing profiles.
  - US 03.03.01: Removing images.
  - US 03.03.02: Removing hashed QR code data.
  - US 03.04.01: Browsing events.
  - US 03.05.01: Browsing profiles.
  - US 03.06.01: Browsing images.
  - US 03.07.01: Removing facilities violating app policy.

**Harmanna:**
- Assist Yash with UI development.
Later, help redo UML and CRC cards.

**Jschen:**
- Complete previous tickets, which need verification by Ford. The goal is to finish by Thursday.
- Collaborate with Yash and Mannat after current tickets are completed.

**Qdinh:**
- Continue working on notification tickets.
- Redo the UI for notifications display.
- Tickets assigned:
  - US 02.07.02: Sending notifications to selected entrants.
  - US 02.07.01: Sending notifications to waiting list entrants.
  - US 02.05.01: Notifying chosen entrants.
  - US 02.07.03: Sending notifications to canceled entrants.

***
### Meeting #6
### Main Goals:
- Ensure all tickets are completed by Sunday morning.  
- Redesign the notification item:  
  - Remove the picture and replace it with the message, making it clearer.  
  - Allocate around half of the picture height to the message.  
  - Focus more on the event message.  
  - Indicate at the top that the user has joined the event.  
  - Redo the null condition handling.  
- Add event end time during event creation.  
- Redo the main activity to properly display the home fragment.  
- Prepare thoroughly for next week's demo:  
  - Arrive on time (4:30 PM).  
  - Include as many story points as possible.  
  - Decide responsibilities for demo tasks.  
  - Set up three emulators for three views.  
  - Prepare a backup demo in case the app fails.  
  - Be ready for Q&A.  

### Takeaways: 
- Agreement to focus on improving the clarity and layout of notifications.  
- Consensus on the importance of comprehensive preparation for the demo.  

### Improvements Needed: 
- UI enhancements, especially for notification clarity and layout.  
- Follow coding conventions for handling null conditions and branch cleanup.  
- Ensure all documents are updated, and feedback from Project 3 is addressed.  
- Add at least one test case per user story for better testing coverage.  