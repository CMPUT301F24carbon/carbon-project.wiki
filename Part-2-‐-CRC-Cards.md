## CRC Cards for Event Lottery System

### Actors
* Entrant: a person who signs up for an event
* Organizer: the entity that runs the event
* Administrator: The entity that administers and runs the infrastructure

### Entrant
| Responsibilities  | Collaborators|
| ------------- | ------------- |
| Login by using device fingerprint or by id | FirebaseService |
| Manage clients personal information such as name, address, phone number | FirebaseService |
| Generate profile image deterministically based on profile name if no image is uploaded | FirebaseService |
| Join and unjoin waiting lists for any event | Event, Organizer |
| Scan the QR code to view event details or join the waiting list | Event, QRCodeService |
| Accept or decline invitations to events | Event, NotificationService |
| Update their information (name, email, phone) | FirebaseService |
| Receive notifications for lottery results, event updates, and cancellations | NotificationService |
| Opt-in or opt-out of notifications from organizers and admin | NotificationService, Organizer, Admin |
| Upload or delete profile picture | FirebaseService |
| Report an event| Admin |
| Request to delete their profile | Admin |

### Organizer
| Responsibilities  | Collaborators|
| ------------- | ------------- |
| Include all the functions as an entrant | Entrant |
| Create and manage events such as date, time, location, capacity, price | Event |
| Generate and save a QR code for event promotion | Event, QRCodeService |
| Notify entrants of their selection and send event updates | Entrant, NotificationService|
| Replace entrants in the lottery pool when someone cancels | LotterySystem, Event |
| View and manage the list of entrants for an event | Entrant |
| Check entrants' location on a map | Entrant, Event |
| Designate an entrant who will be selected | Entrant, Event | 
| Notify selected entrants and handle cancellations | NotificationService, Event |
| Cancel or update event details | Event, FirebaseService |
| Request to delete their profile | Admin |
| Request to delete their event | Admin |

### Event
| Responsibilities  | Collaborators|
| ------------- | ------------- |
| Store event details such as name, date, time, location, capacity and description | Organizer, FirebaseService |
| Manage the waiting list for the event | Entrant |
| Randomly select entrant when registration closes | Organizer, Lottery System |
| Handle re-sampling for cancellations or declines | LotterySystem, Organizer |
| Provide event QR code for participants | Organizer, QRCodeService |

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

### QRCodeService
| Responsibilities  | Collaborators|
| ------------- | ------------- |
| Generate and manage QR codes for event promotion | Event |
| Allow entrants to scan QR codes to join waiting lists or view event details | Entrant, Event |

### Facility
| Responsibilities  | Collaborators|
| ------------- | ------------- |
| Have profile that is editable by an Organizer | Organizer |
| Hold list of Events unique to this facility | Event |
| Allow Admin to delete events at this facility | Admin, Event |

### FacilityList
| Responsibilities  | Collaborators|
| ------------- | ------------- |
| Hold and display a list of all Facilities registered on the app | Facility |
| Allow Admin to delete a facility and all associated events | Admin, Facility |

### UserList
| Responsibilities  | Collaborators|
| ------------- | ------------- |
| Hold list of  User profiles registered on app | Entrant, Organizer, Admin |
| Allow Admin to delete users that violate rules | Admin, Entrant, Organizer |
