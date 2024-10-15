See also [Projects/Product Backlog](https://github.com/orgs/CMPUT301F24carbon/projects/6/views/1) for more details

---

### **Product Backlog**

---

#### **Entrant Features**

1. **Login via QR Code for Events**
   - US 01.07.01: As an entrant, I want to be identified by my device, so that I don't have to use a username and password.
   - **Effort**: 3
   - **Priority**: High

2. **View Event Details by Scanning QR Code**
   - US 01.06.01: As an entrant, I want to view event details within the app by scanning the promotional QR code.
   - **Effort**: 2
   - **Priority**: High

3. **Join/Leave Waiting List for Event**
   - US 01.01.01: As an entrant, I want to join the waiting list for a specific event.
   - US 01.01.02: As an entrant, I want to leave the waiting list for a specific event.
   - **Effort**: 3
   - **Priority**: High

4. **Profile Management (Personal Information)**
   - US 01.02.01: As an entrant, I want to provide my personal information such as name, email, and optional phone number in the app.
   - US 01.02.02: As an entrant, I want to update information such as name, email, and contact information on my profile.
   - **Effort**: 3
   - **Priority**: Medium

5. **Profile Picture Upload/Generation**
   - US 01.03.01: As an entrant, I want to upload a profile picture for a more personalized experience.
   - US 01.03.02: As an entrant, I want to remove the profile picture if need be.
   - US 01.03.03: As an entrant, I want my profile picture to be deterministically generated from my profile name if I haven't uploaded a profile image yet.
   - **Effort**: 3
   - **Priority**: Medium

6. **Lottery Notifications**
   - US 01.04.01: As an entrant, I want to receive notifications when chosen from the waiting list (lottery).
   - US 01.04.02: As an entrant, I want to receive notifications of not being chosen.
   - **Effort**: 2
   - **Priority**: High

7. **Accept/Decline Event Registration Invitation**
   - US 01.05.02: As an entrant, I want to be able to accept the invitation to register/sign up when chosen to participate in an event.
   - US 01.05.03: As an entrant, I want to be able to decline an invitation when chosen to participate in an event.
   - **Effort**: 2
   - **Priority**: High

8. **Opt-Out of Notifications**
   - US 01.04.03: As an entrant, I want to opt out of receiving notifications from organizers and admin.
   - **Effort**: 2
   - **Priority**: Medium

---

#### **Organizer Features**

9. **Create Event & Generate QR Code**
   - US 02.01.01: As an organizer, I want to create a new event and generate a unique promotional QR code that links to the event description and event poster.
   - **Effort**: 5
   - **Priority**: High

10. **Event Poster Upload**
    - US 02.04.01: As an organizer, I want to upload an event poster to provide visual information to entrants.
    - **Effort**: 3
    - **Priority**: Medium

11. **View Entrants on Waiting List**
    - US 02.02.01: As an organizer, I want to view the list of entrants who joined my event waiting list.
    - **Effort**: 2
    - **Priority**: High

12. **Set Lottery System Parameters**
    - US 02.05.02: As an organizer, I want to set the system to sample a specified number of attendees to register for the event.
    - **Effort**: 3
    - **Priority**: High

13. **Notify Entrants**
    - US 02.07.01: As an organizer, I want to send notifications to all entrants on the waiting list.
    - US 02.07.02: As an organizer, I want to send notifications to all selected entrants.
    - **Effort**: 2
    - **Priority**: Medium

14. **Replace Cancelled Entrants**
    - US 02.05.03: As an organizer, I want to be able to draw a replacement applicant from the pooling system when a previously selected applicant cancels or rejects the invitation.
    - **Effort**: 3
    - **Priority**: Medium

---

#### **Admin Features**

15. **Remove Events**
    - US 03.01.01: As an administrator, I want to be able to remove events.
    - **Effort**: 2
    - **Priority**: Medium

16. **Remove Profiles**
    - US 03.02.01: As an administrator, I want to be able to remove profiles.
    - **Effort**: 2
    - **Priority**: Medium

17. **Remove Event Posters/QR Codes**
    - US 03.03.01: As an administrator, I want to be able to remove images.
    - US 03.03.02: As an administrator, I want to be able to remove hashed QR code data.
    - **Effort**: 3
    - **Priority**: Medium

---

#### **Non-Functional & Integration Tasks**

18. **Firebase Integration**
    - Store event details, waiting lists, profiles, and notifications.
    - **Effort**: 5
    - **Priority**: High

19. **QR Code Scanning Integration**
    - Implement QR code scanning using Zebra crossing libraries or Google QR scanning libraries.
    - **Effort**: 4
    - **Priority**: High

20. **Notification System**
    - Integrate notifications for entrants and organizers.
    - **Effort**: 4
    - **Priority**: High