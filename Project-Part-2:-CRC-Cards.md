Project Part 2: CRC Cards

# **Models CRC Cards**

### **Entrant**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Enroll in or withdraw from event waiting lists. <br> - Update personal details (full name, email address, phone number, profile image). <br> - Add, delete, or set a default profile picture. <br> - Receive and manage notification settings. <br> - Approve or reject event invitations. <br> - Access event information through QR codes. <br> - Authenticate using device-based methods. | - Event <br> - NotificationSys <br> - QRCode |

### **Organizer**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Develop and oversee event creation and management. <br> - Upload or modify event promotional materials. <br> - Generate and maintain QR codes for events. <br> - Monitor and manage entrants on waiting lists. <br> - Define participant limits for events. <br> - Dispatch notifications to participants. <br> - Choose or replace event attendees. <br> - View lists of selected, canceled, and confirmed attendees. | - Event <br> - NotificationSys <br> - QRCode <br> - Entrant <br> - Facility |

### **Admin**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Remove events, user profiles, images, facilities, and encrypted QR codes that violate <br> - Browse and review events, user profiles, and images. | - Event <br> - Profile <br> - Image <br> - QRCode <br> - Facility |

### **User**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Serve as a general user entity to implement Entrant, Organizer, and Admin roles. <br> - Handle user sign-in and registration processes. <br> - Manage user account configurations. <br> - Facilitate device-based user identification. <br> - Ensure secure access without traditional usernames or passwords. | - Entrant <br> - Organizer <br> - Admin |

### **Invitation**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Create and manage invitations for event entrants. <br> - Track the status of each invitation (e.g., sent, accepted, declined). <br> - Associate invitations with specific events and entrants. <br> - Handle the lifecycle of an invitation from creation to response. <br> - Facilitate the registration process upon invitation acceptance. | - Event <br> - Entrant <br> - NotificationSys <br> - QRCode |

### **Event**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Maintain event title and venue information. <br> - Store event cost, description, capacity, and category. <br> - Keep event poster images and QR codes. <br> - Manage entrants on the waiting list. <br> - Create QR codes for events. | - Facility <br> - Organizer <br> - Entrant <br> - NotificationSys <br> - QRCode |

### **Facility**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Store facility name, address, and description details. <br> -  Maintain information about the organizing entity. <br> - Oversee events hosted at the facility. <br> - Process QR code scans for events at the facility. | - Event <br> - Organizer <br> - QRCode |

### **NotificationSys**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Dispatch notifications regarding event outcomes (accepted, declined, substituted). <br> - Manage user preferences for receiving notifications. | - Entrant <br> - Organizer <br> - Event <br> - Invitation |

### **QRCode**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Create unique QR codes for each event. <br> - Scan QR codes to access event information. <br> - Save and delete QR code data in the database. | - Event <br> - Organizer <br> - Entrant <br> - Admin |

---

# **Controllers CRC Cards**

### **EntrantController**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Manage entrant sign-up and waiting list operations. <br> - Handle acceptance or rejection of event invitations. <br> - Update entrant profile information. <br> - Process QR code scans for accessing event details. | - Entrant <br> - Event <br> - NotificationSys <br> - QRCode <br> - ProfileView <br> - AddEditDeleteProfile <br> - EventsView <br> - EventView |

### **OrganizerController**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Oversee event creation, modification, and removal. <br> - Generate and save QR codes for events. <br> - Monitor and manage waiting lists and participant lists. <br> - Dispatch notifications to participants. <br> - Manage organizer profile information. | - Event <br> - QRCode <br> - NotificationSys <br> - Organizer <br> - EventsView <br> - EventView <br> - AddEditDeleteEvent <br> - ProfileView <br> - AddEditDeleteProfile <br> - WaitingListView |

### **AdminController**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Perform administrative duties such as removing events, user profiles, and images. <br> - Browse and review lists of events and user profiles. <br> - Eliminate content that violates policies (QR codes, facilities). | - Event <br> - QRCode <br> - Facility <br> - Admin <br> - AdminDashboardView <br> - ProfilesView <br> - ProfileView <br> - AddEditDeleteProfileView <br> - EventsView <br> - AddEditDeleteEventView <br> - FacilitiesView <br> - FacilityView <br> - AddEditDeleteFacilityView <br> - QRCodeScanView |

### **InvitationController**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Create and send invitations to entrants upon event selection. <br> - Update invitation statuses based on entrant responses. <br> - Manage the invitation lifecycle, including cancellations and re-invitations. <br> - Facilitate communication between entrants and organizers regarding invitations | - Invitation <br> - Entrant <br> - Event <br> - NotificationSys <br> - QRCode <br> - InvitationResponseFragment

### **EventController**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Manage the entire event lifecycle (creation, updates, deletion). <br> - Oversee event details such as availability, participation status, and selection state. <br> - Handle event promotional materials and waiting lists. <br> - Substitute participants who decline invitations. <br> - Cancel participant invitations as needed. | - Event <br> - NotificationSys <br> - Entrant <br> - Organizer <br> - EventsView <br> - EventView <br> - AddEditDeleteEventView <br> - FacilityView <br> - ProfileView <br> - InvitationResponseFragment |

### **FacilityController**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Manage the lifecycle of facilities (creation, updates, deletion). | - Facility <br> - Organizer <br> - FacilitiesView <br> - FacilityView <br> - AddEditDeleteFacilityView|

### **NotificationController**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Send notifications regarding event statuses (accepted, declined, substituted). <br> - Manage user notification preferences. <br> - Enable users to opt in or out of receiving notifications. | - NotificationSys <br> - Entrant <br> - Organizer <br> - InvitationResponseFragment <br> - EventView |

### **QRCodeController**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Create and manage QR codes for events. <br> - Save and remove encrypted QR codes. <br> - Handle QR code scanning for event sign-up. | - Event <br> - Entrant <br> - QRCode <br> - QRCodeScanView <br> - AddEditDeleteProfile |

### **SecurityController**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Manage device-based user identification and authentication. <br> - Ensure secure access for users without traditional usernames or passwords. | - User <br> - ProfileView <br> - AddEditDeleteProfileView|

### **PhotoSelecterController**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Manage the selection of images for user profiles and event posters. | - Entrant <br> - Event <br> - PhotoSelecterFragment |

### **MapController**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Manage the locations of entrants on event waiting lists. <br> - Handle pin interactions on maps. | - Event <br> - Organizer <br> - MapView |

### **NavController**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Control navigation flow between different views. | - User <br> - HomeView <br> - EventsView <br> -AdminDashboardView <br> - QRCodeScanView <br> - FacilitiesView <br> - MapView <br> - ProfileView <br> - ProfilesView |

---

# **Views CRC Cards**

### **HomeView**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Display events associated with the user. | - User <br>  - Event <br> -QRCode <br> |

### **ProfilesView**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Show user profiles. <br> - Allow modification of profile information. | - Admin <br> - NotificationSys |

### **ProfileView**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Show profile details (name, email, phone, profile image). <br> - Allow editing of profile information. <br> - Enable opting in or out of notifications from organizers. | - Entrant <br> - NotificationSys |

### **AddEditDeleteProfileView**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Display profile information. <br> - Add or edit profiles. <br> - Remove profiles. | - Entrant <br> - Organizer |

### **PhotoSelecterFragment**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Present available images for user selection. | - Entrant <br> - Event |

### **InvitationView**

| **Responsibilities** | **Collaborators** |
|-|-|
|- Display invitation details, status, and response options to entrants. | - Invitation <br> - Entrant|

### **InvitationResponseFragment**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Show the status of event invitations. <br> - Allow entrants to accept or decline invitations. | - Invitation <br> - Event <br> - Entrant |

### **EventsView**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Display a list of the user's events. <br> - Show event statistics and waiting lists. | - Event <br> - Entrant <br> - Organizer |

### **EventView**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Present event details. <br> - Display event poster and description. | - Event <br> - Organizer <br> - QRCode |

### **AddEditDeleteEventView**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Show event information. <br> - Add or modify events. <br> - Delete Events. | - Event |

### **AdminDashboardView**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Show lists of all events, profiles, and images. | - Event <br> - User |

### **FacilitiesView**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Display facility locations and the number of active events. | - Facility |

### **FacilityView**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Show facility details and associated events. | - Facility <br> - Event |

### **AddEditDeleteFacilityView**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Show facility information. <br> - Add or modify facilities. <br> - Delete facility. | - Facility |

### **MapView**

| **Responsibilities** | **Collaborators** |
|-|-|
|- Display maps showing entrant sign-ups for events. | - Event <br> - Entrant <br> - Organizer |

### **QRCodeScanView**

| **Responsibilities** | **Collaborators** |
|-|-|
| - Provide an interface for scanning QR codes to view event details or register. <br> - Display event QR codes. | - QRCode <br> - Event |

---
