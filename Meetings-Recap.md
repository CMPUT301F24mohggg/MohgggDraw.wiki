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

