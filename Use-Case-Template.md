### 1. Use Case: Login

**Name:** Login User

**Brief Description:** This use case describes how a user connects to the community platform by providing their credentials. The system verifies the credentials and grants access to the user account.

**Actors:**
- User
- DB

**Preconditions:**
- The user must have a registered account.
- The user is on the login page.

**Basic Flow:**
1. The user navigates to the login page.
2. The user enters their username and password.
3. The user clicks the "Connect" button.
4. The system verifies the credentials provided.
5. The system grants access and directs the user to his home page.

**Alternate Flows:**
1. The system will display a "I forgot my password" button. The user will be able to reset his password with the help of a link that will be sent to the email with which he registered with the system.

**Exception Flows:**
-The system displays an error message indicating invalid credentials.
- The system displays a general error message.

**Post conditions:**
- The user is logged in and directed to his home page.

---
### 1.1 Use Case: Sign Up

**Name:** Sign Up

**Brief Description:** This use case describes how a user registers on the community platform. The user enters an email, password and personal details. At the end of the process, the details are saved in the system for connecting to the website.

**Actors:**
- User
- DB

**Preconditions:**
- The user has an email address.

**Basic Flow:**
1. The user navigates to the registration page.
2. The user enters the email, password and personal details.
3. The user clicks the "Register" button.
4. The system saves the user's data.
5. The system navigates the user to the login page.

**Exception Flows:**
- The user registered with an existing email in the system: an error message will be displayed asking the user for a different email.

**Post conditions:**
- The user can connect to the system with the email and password he provided.

---


### 2. Use Case: View Personal Calendar

**Name:** User View Personal Calendar

**Brief Description:** This use case describes how a user views their personal calendar to see the events they have registered for on the community platform. The system displays the user's calendar with all scheduled events.

**Actors:**
- User
- System

**Preconditions:**
- The user must be logged in.
- The user must have registered for events that are displayed on the calendar.

**Basic Flow:**
1. User navigates to the personal calendar page.
2. System retrieves the user's registered events.
3. System displays the personal calendar with the events highlighted.
4. User views the details of the events on their calendar.

**Alternate Flows:**
- 2a. User filters events by date or type:
  - System applies the filter criteria.
  - System updates the calendar view according to the applied filters.
- 2b. User views event details:
  - User clicks on an event.
  - System displays detailed information about the selected event.

**Exception Flows:**
- 3a. System encounters a technical issue while retrieving events:
  - System displays an error message.

**Post Conditions:**
- User's personal calendar is displayed with all registered events.
- User can see and interact with the event details on their calendar.

### 2.1 Use Case: Registration for the Event

**Name:** User Register for Event

**Brief Description:** This use case describes how a user registers for an event through the community platform. The system updates the event's participant list.

**Actors:**
- User
- System

**Preconditions:**
- The user must be logged in.
- The event must be available for registration.

**Basic Flow:**
1. User navigates to the events page.
2. User selects an event to register for.
3. User clicks the "Register" button.
4. System updates the participant list.
5. System sends a confirmation message to the user.

**Alternate Flows:**
- 2a. User views event details before registering:
  - System displays detailed information about the event.
  - User decides to register for the event.

**Exception Flows:**
- 4a. Event registration is closed:
  - System displays a message indicating that registration is closed.
- 4b. Event is full:
  - System displays a message indicating that the event is fully booked.
- 4c. User encounters a technical issue during registration:
  - System displays an error message.
  - System logs the issue for further investigation.

**Post Conditions:**
- User is registered for the event.
- Event's participant list is updated.

---

### 2.2 Use Case: Cancellation of Event Registration

**Name:** User Cancel Event Registration

**Brief Description:** This use case describes how a user cancels their registration for an event through the community platform. The system updates the event's participant list accordingly.

**Actors:**
- User
- System

**Preconditions:**
- The user must be logged in.
- The user must be registered for the event.

**Basic Flow:**
1. User navigates to their registered events page.
2. User selects an event to cancel registration.
3. User clicks the "Cancel Registration" button.
4. System updates the participant list.
5. System sends a confirmation message to the user.

**Alternate Flows:**
- 2a. User views event details before canceling registration:
  - System displays detailed information about the event.
  - User decides to cancel their registration.

**Exception Flows:**
- 4a. User encounters a technical issue during cancellation:
  - System displays an error message.
  - System logs the issue for further investigation.

**Post Conditions:**
- User's registration for the event is canceled.
- Event's participant list is updated.

---

### 2.3 Use Case: Update Personal Calendar

**Name:** User Update Personal Calendar

**Brief Description:** This use case describes how a user updates their personal calendar by adding or removing events they have registered for or canceled through the community platform.

**Actors:**
- User
- System

**Preconditions:**
- The user must be logged in.
- The user must have events they can add to or remove from their personal calendar.

**Basic Flow:**
1. User navigates to their personal calendar page.
2. User selects an event to add or remove.
3. User clicks the "Add to Calendar" or "Remove from Calendar" button.
4. System updates the user's personal calendar.
5. System sends a confirmation message to the user.

**Alternate Flows:**
- 2a. User views event details before adding or removing:
  - System displays detailed information about the event.
  - User decides to add or remove the event from their calendar.

**Exception Flows:**
- 4a. User encounters a technical issue during the update:
  - System displays an error message.
  - System logs the issue for further investigation.

**Post Conditions:**
- User's personal calendar is updated with the added or removed event.
- Event information is accurately reflected in the user's personal calendar.

### 3. Use Case: View User Settings

**Name:** View Personal Information

**Brief Description:** This use case describes how a user views their personal information on the community platform. The system retrieves and displays the user's information.

**Actors:**
- User
- System

**Preconditions:**

- The user must be logged in.
- Basic Flow:

**Basic Flow:**
User navigates to the profile or personal information page.
System retrieves the user's personal information from the database.
System displays the personal information to the user.

**Exception Flows:**
2a. System encounters a technical issue while retrieving information:
System displays an error message.

**Post Conditions:**
- User's personal information is displayed on the screen.
- The user remains logged in.

### 3.1 Use Case: Update Personal Information

**Name:** Update Personal Information

**Brief Description:** This use case describes how a user updates their personal information on the community platform. It extends the "View Personal Information" use case by allowing the user to make changes to their information.

**Actors:**
- User
- System

**Preconditions:**
- The user must be logged in.
- User is viewing their personal information that already saved in the system.

**Basic Flow:**

1.User clicks the "Edit" button on the personal information page.
2.System enables the editable fields for personal information.
3.User updates the desired information.
4.User clicks the "Save" button.
5.System validates the updated information.
6.System updates the user's information in the database.
7.System confirms the changes to the user.

**Alternate Flows:**

3a. User decides to discard changes:
User clicks the "Cancel" button.
System discards any changes and returns to the view mode.

**Exception Flows:**

5a. System encounters a validation error (e.g., invalid age):
System displays an error message.

**Post Conditions:**

- User's personal information is updated in the database.
- User receives confirmation of the changes.
- The user remains logged in.
---

### 3.2 Use Case: Share Personal Story

**Name:** Share Personal Story

**Brief Description:** This use case describes how a user shares a personal story on the community platform. The system allows the user to create, edit, and publish their story for other community members to view and interact with.

**Actors:**
- User
- System

**Preconditions:**
- The user must be logged in.
- The user must have the necessary permissions to post content.

**Basic Flow:**
1. User navigates to the "Share Your Story" page.
2. User clicks the "Create New Story" button.
3. User enters the title and content of the story.
4. User optionally uploads images or media to accompany the story.
5. User clicks the "Publish" button.
6. System saves the story and makes it available to the community.
7. System sends a confirmation message to the user.

**Alternate Flows:**
- 2a. User views guidelines or tips for sharing stories before creating a story:
  - System displays guidelines or tips.
  - User decides to create and share their story.
- 4a. User saves the story as a draft:
  - System saves the story as a draft.
  - User can return to edit and publish the story later.

**Exception Flows:**
- 6a. System encounters a technical issue while saving or publishing the story:
  - System displays an error message.
 

**Post Conditions:**
- User's story is published and available to the community.
- Other community members can view the story.

### 4. Use Case: View and Submit Inquiry
Name: User View and Submit Inquiry

Brief Description: This use case describes how a user views and submits inquiries to the community platform for support or information.

Actors:
User
DB

Preconditions:
The user must be logged in.

Basic Flow:
User navigates to the inquiries page.
User selects the option to submit a new inquiry.
User fills in the inquiry form with the required details.
User submits the inquiry.
System records the inquiry and sends a confirmation to the user.
System routes the inquiry to the site manager.

Alternate Flows:
System displays a list of past inquiries and their statuses.

Exception Flows:
-System prompts the user to fill in the missing details.
-System encounters a technical issue while recording the inquiry threfore displays an error message.

Post Conditions:
Inquiry is recorded in the system.
User receives confirmation of the submission.
Inquiry is routed to the site managers.

---

### 5. Use Case: Add Event to Calendar

**Name:** User Add Event to Calendar

**Brief Description:** This use case describes how a user adds an event to their personal calendar on the community platform. The system updates the user's calendar and provides reminders if configured.

**Actors:**
- User
- System

**Preconditions:**
- The user must be logged in.
- The event must be available.

**Basic Flow:**
1. User navigates to the events page.
2. User selects an event to add to their calendar.
3. User clicks the "Add to Calendar" button.
4. System updates the user's personal calendar with the event.
5. System confirms the addition to the user.

**Alternate Flows:**
- 2a. User views event details before adding it to the calendar:
  - System displays detailed information about the event.
  - User decides to add the event to their calendar.

**Exception Flows:**
- 4a. System encounters a technical issue while updating the calendar:
  - System displays an error message.
  - System logs the issue for further investigation.

**Post Conditions:**
- Event is added to the user's personal calendar.
- User receives confirmation of the addition.

### 6. Use Case: Navigate to Organization's Social Media

**Name:** User Navigate to Organization's Social Media

**Brief Description:** This use case describes how a user navigates to the community organization's social media pages through the community platform. The system provides links to the organization's social media profiles.

**Actors:**
- User
- System

**Preconditions:**
- The user must be logged in.

**Basic Flow:**
1. User navigates to the community platform's homepage or social media section.
2. User selects a social media icon or link corresponding to the organization's social media page.
3. System redirects the user to the selected social media page in a new browser tab or window.

**Alternate Flows:**
- 2a. User views additional information about the social media presence:
  - System displays brief information about the organization's social media activities.
  - User decides to navigate to the social media page.

**Exception Flows:**
- 3a. User encounters a broken link or technical issue:
  - System displays an error message.


**Post Conditions:**
- User is redirected to the organization's social media page.

### 7. Use Case: Chat

**Name:**Chat

**Brief Description:** This use case describes how users initiate and engage in chat sessions with other users through the community platform. The system facilitates real-time communication between users.

**Actors:**
- User
- System

**Preconditions:**
- The user must be logged in.
- The user must have permission to chat with other users.

**Basic Flow:**
1. User navigates to the chat section of the community platform.
2. User selects a contact or searches for a user to chat with.
3. User clicks the "Start Chat" button.
4. System opens a chat window and establishes a connection between the users.
5. Users engage in a chat session.
6. System logs the chat conversation for record-keeping.
7. Chat session ends when users decide to end the conversation.

**Alternate Flows:**
- 2a. User views user's profile before starting the chat:
  - System displays the selected user's profile information.
  - User decides to initiate a chat session.

**Exception Flows:**
- 3a. Selected user is unavailable:
  - System displays a message indicating that the user is unavailable.

**Post Conditions:**
- Users' conversation is logged for future reference.
- Users have successfully communicated via the chat session.

### 8. Use Case: Link to Download Files

**Name:** Link to Download Files

**Brief Description:** This use case describes how a user accesses and downloads files from the community platform. The system provides a link that redirects the user to a website where the file can be downloaded.

**Actors:**
- User
- System

**Preconditions:**

- The user must be logged in.
- The user is on the page with the file download link.

**Basic Flow:**

1. The user navigates to the page containing the file download links.
2. The user selects the desired link
3. The user clicks the "Download" link.
4. The system redirects the user to the website where the file is hosted.

**Exception Flows:**

The system encounters a technical issue while redirecting to the external website:
The system displays a general error message.

**Post Conditions:**

- The user is redirected to the external website where they can download the file.

## 9. Use Case: View Inquiry

**Name:** User View Inquiry

**Brief Description:** This use case describes how a user views their inquiries or responses to inquiries they have made on the community platform. The system displays the details and status of the inquiries.

**Actors:**
- User
- System

**Preconditions:**
- The user must be logged in.


**Basic Flow:**
1. User navigates to the "My Inquiries" page.
2. System retrieves the list of inquiries made by the user.
3. System displays the list of inquiries with their status and details.
4. User selects an inquiry to view detailed information.
5. System displays the detailed view of the selected inquiry, including responses or updates.

**Exception Flows:**
- 3a. System encounters a technical issue while retrieving inquiries:
  - System displays an error message.
  - System logs the issue for further investigation.

**Post Conditions:**
- User views the details and status of their inquiries.
- User can see responses or updates related to their inquiries.

## 10.1 Use Case: Respond to Inquiry

**Name:** User Respond to Inquiry

**Brief Description:** This use case describes how a user responds to an inquiry on the community platform. The system allows the user to provide responses and updates to inquiries they have received.

**Actors:**
- User
- System

**Preconditions:**
- The user must be logged in.
- The user must have received inquiries that require a response.

**Basic Flow:**
1. User navigates to the "Inquiries Received" page.
2. System retrieves the list of inquiries directed to the user.
3. User selects an inquiry to respond to.
4. System displays the details of the selected inquiry.
5. User enters their response in the provided text box.
6. User clicks the "Submit Response" button.
7. System saves the response and updates the inquiry status.
8. System sends a confirmation message to the user.

**Alternate Flows:**
- 3a. User views additional information or context before responding:
  - System displays related information or context about the inquiry.
  - User decides to respond to the inquiry.

**Exception Flows:**
- 7a. System encounters a technical issue while saving the response:
  - System displays an error message.


**Post Conditions:**
- User's response is saved and associated with the inquiry.
- Inquiry status is updated to reflect the new response.
- The inquiring party is notified of the response.

---
### 11. Use Case: Manage Events
**Name:** Manage Events

**Brief Description:** This use case describes how a admin add, edit or delete event from calendar.

**Actors:**
Admin
DB

**Preconditions:**
The Admin must be logged in to the system.

**Basic Flow:**
Admin navigates to the calendar page.
Admin selects the relevent date.
Admin recieve details about the events in this date.
Admin choose which action to use - Add, edit or delete event.
System records the event.

**Alternate Flows:**
- Admin decide to not take an action.

**Exception Flows:**
- The system fails to update the event data - an error message will be displayed.

**Post Conditions:**
-The event data will be saved in the system and displayed to the other users of the website on the calendar page.

---