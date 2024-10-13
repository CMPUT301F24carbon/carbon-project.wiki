## CRC Cards for Event Lottery System

### Actors
* Entrant: a person who signs up for an event
* Organizer: the entity that runs the event
* Administrator: The entity that administers and runs the infrastructure

### Entrant
| Responsibilities  | Collaborators|
| ------------- | ------------- |
| Login by using device fingerprint | FirebaseService |
| Manage clients personal information such as name, address, phone number | FirebaseService |
| Generate profile image according to profile name | FirebaseService |
| Join and unjoin waiting lists for any event | Event |
| Scan the QR code to view and join an event | Event |
| Accept or decline invitations to events | Event |
| Update their information | FirebaseService |
| Receive notifications for lottery results and updates | NotificationService |
| Request to delete their profile | Admin |
| Request to delete an event | Admin |
| Opt out of notifications from organizers and admin | NotificationService |

### Organizer
| Responsibilities  | Collaborators|
| ------------- | ------------- |
| Include all the functions as an entrant | Entrant |
| Create and manage events such as date, time, location, capacity, price | Event |
| Delete an existing event | Event |
| Generate and save a QR code for event promotion | Event |
| Send notification to certain Entrants | Entrant, NotificationService|
| View and manage the list of entrants for an event | Entrant |
| Check entrants' location on a map | Entrant, Event |
| Designate a entrant who will be selected | Entrant, Event | 
| Notify selected entrants and handle cancellations | NotificationService, Event |
| Request to delete their profile | Admin |

### Event
| Responsibilities  | Collaborators|
| ------------- | ------------- |
| Store event details such as name, date, time, location and capacity| Entrant, Organizer, FirebaseService |
| Manage the waiting list for the event | Entrant |
| Randomly select entrant when registration closes | Organizer, Lottery System |

### Lottery System
| Responsibilities  | Collaborators|
| ------------- | ------------- |
| Randomly select entrants from event waiting lists | Event |
| Re-sample entrants when someone declines or cancels | Event, Organizer|

### Admin
| Responsibilities  | Collaborators|
| ------------- | ------------- |
| Manage and delete events, profiles, or inappropriate QR codes | Event, Organizer, Entrant, QRCodeService |
| Oversee event registrations and participant lists for all events | Entrant, Organizer |
| Enforce app policy and remove non-compliant content or users | Organizer, Entrant |
| Browse events, profiles, and QR codes to ensure app integrity | Event, Organizer, FirebaseService |
| Manage notifications and ensure communication remains compliant | NotificationService |

### NotificationService
| Responsibilities  | Collaborators|
| ------------- | ------------- |
| Send notifications to entrants for lottery results, cancellations, or event updates| Entrant, Organizer |
| Notify organizers about event updates or entrant status changes | Organizer, Event, FirebaseService |
| Handle opting in/out of notifications by entrants and organizers | Entrant, Organizer |
| Handle opt out functionality for users | Entrant|