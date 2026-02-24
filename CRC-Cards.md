CRC Cards:


| User |  |
| :--- | :---: |
| RESPONSIBILITIES: | COLLABORATORS:|
Represents an entrant (joins events), organizer (runs events), or administrator (manages the application) | Entrant |
|| Organizer |
|| Administrator |


| Organizer |  |
| :--- | :---: |
| RESPONSIBILITIES: | COLLABORATORS:|
Contains the organizer’s information such as their name. | Entrant |
Can see list of entrants enrolled for a specific event.
Can cancel entrants that did not sign up for an event.
Can export the final list of enrolled entrants in CSV format.
Can send notifications to all entrants on the waiting list, selected entrants, and cancelled entrants |

| Entrant |  |
| :--- | :---: |
| RESPONSIBILITIES: | COLLABORATORS:|
Join the waiting list for an event | Event |
Leave the waiting list for an event | 
View available events and join waiting lists
Provide and update their profile information
Receive and view notifications
Accept an invitation for an event
Decline an invitation for an event
View the lottery selection criteria or process |

| Event |  |
| :--- | :---: |
| RESPONSIBILITIES: | COLLABORATORS:|
Contains the event’s information such as the name, list of entrants enrolled, waiting list, organizer | Entrant |
Promote next entrant from waiting list
Store event settings (geolocation required, waiting list limit)
Store and provide event poster
Link to lottery selection criteria |

| Administrator |  |
| :--- | :---: |
| RESPONSIBILITIES: | COLLABORATORS:|
Contains the administrator’s information such as their name, event(s). | Organizer |
Can remove events, profiles, and images. | Entrant |
Can browse events, profiles, and images. | Event |
Can remove organizers that violate app policy.
Can review logs of all notifications sent to entrants by organizers |

| DeviceIdentity | |
| :--- | :---: |
| RESPONSIBILITIES: | COLLABORATORS: |
Store device identifier | Entrant |
Provide device ID to system |

| QRCodeGenerator | |
| :--- | :---: |
| RESPONSIBILITIES: | COLLABORATORS: |
Generate unique QR code for event | Event |
Encode event ID/link into QR
Provide QR image for poster |

| Poster | | 
| :--- | :---: |
| RESPONSIBILITIES: | COLLABORATORS: |
Store poster reference (image URI/file path) | Event |
Provide poster for display |
