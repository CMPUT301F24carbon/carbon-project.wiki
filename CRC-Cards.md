## CRC Cards for Event Lottery System

### Actors
* Entrant: a person who signs up for an event
* Organizer: the entity that runs the event
* Administrator: The entity that administers and runs the infrastructure

### Entrant
| Responsibilities  | Collaborators|
| ------------- | ------------- |
| Manage clients personal information such as name, address, phone number | Event, Organizer |
| Join and unjoin waiting lists for any event | Event |
| Update their information | Client |
| Request to delete their profile | Client, Admin |

### Organizer
| Responsibilities  | Collaborators|
| ------------- | ------------- |
| Create and manage events such as date, time, location, capacity, price | Event |
| View and manage the list of entrants for an event | Entrant |

### Event
| Responsibilities  | Collaborators|
| ------------- | ------------- |
| Store event details such as name, date, time, location and capacity| Entrant, Organizer |
| Manage the waiting list for the event | Entrant |
| Randomly select entrant when registration closes | Organizer, Client |

### Admin
| Responsibilities  | Collaborators|
| ------------- | ------------- |
| Manage all events such as creating, updating and deleting events | Event |
| Manage client profiles such as deleting or editing them | Entrant |