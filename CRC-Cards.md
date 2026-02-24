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
Leave the waiting list for an event | WaitingListSystem |
View available events and join waiting lists | Profile |
Provide and update their profile information | NotificationSystem |
Receive and view notifications| InvitationSystem |
Accept an invitation for an event| LotterySystem |
Decline an invitation for an event
View the lottery selection criteria or process |

| Event |  |
| :--- | :---: |
| RESPONSIBILITIES: | COLLABORATORS:|
Contains the event’s information such as the name, list of entrants enrolled, waiting list, organizer | Entrant |
Promote next entrant from waiting list | WaitingListSystem |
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


| WaitingListSystem |  |
| :--------------| :---------------|
| RESPONSIBILITIES: | COLLABORATORS: |
| Add entrant to the waiting list | Entrant  |
| Remove entrant from the waiting list | Event  |
| Store the list of entrants for an event | GeoLocationPolicy |
| Provide other entrants a chance to be selected when a selected entrant declines an invitation |  |
| Provide the total number of entrants on the waiting list |  |
| Store join location (if enabled) |  |
| Enforce optional capacity limit |  |

| Profile |  |
| :--------------| :---------------|
| RESPONSIBILITIES: | COLLABORATORS: |
| Store personal information such as name, email and phone number | Entrant  |
| Update personal information |  |
| Delete the user profile |  |

| InvitationSystem |  |
| :--------------| :---------------|
| RESPONSIBILITIES: | COLLABORATORS: |
| Send invitations to entrants | Entrant  |
| Allow entrants to accept invitations | Event  |
| Allow entrants to decline invitations |  |
| Store invitation details (such as accepted or declined) for entrants |  |
| Record when an entrant declines an invitation |  |

| LotterySystem |  |
| :--------------| :---------------|
| RESPONSIBILITIES: | COLLABORATORS: |
| Store lottery selection criteria or guidelines | Entrant  |
| Provide entrants with this information | Event |

| GeoLocationPolicy |  |
| :--------------| :---------------|
| RESPONSIBILITIES: | COLLABORATORS: |
| Store whether geolocation is required | Event  |
| Validate location requirement when joining waiting list | WaitingList |

| Registration |  |
| :--------------| :---------------|
| RESPONSIBILITIES: | COLLABORATORS: |
| Create registration for entrant | Event  |
| Prevent duplicate registration | Entrant |
| Store registration status | RegistrationPeriod |

| RegistrationPeriod |  |
| :--------------| :---------------|
| RESPONSIBILITIES: | COLLABORATORS: |
| Store start and end time | Event  |
| Validate start < end | Organizer |
| Check if registration is open | Registration |

| AuthService |  |
| :--------------| :---------------|
| RESPONSIBILITIES: | COLLABORATORS:|
Identify entrant by device ID | DeviceIdentity |
Auto-login returning user | Entrant |
Create new entrant if device is new |

| QRCodeScanner |  |
| :--- | :---: |
| RESPONSIBILITIES: | COLLABORATORS:|
Decode scanned QR code | EventRepository |
Validate QR data |
Retrieve corresponding event | Event |

| EventRepository |  |
| :--- | :---: |
| RESPONSIBILITIES: | COLLABORATORS:|
Store event data | Event |
Retrieve event by ID | QRCodeGenerator |
Handle event not found cases | QRCodeScanner |

| EventCreationService |  |
| :--- | :---: |
| RESPONSIBILITIES: | COLLABORATORS:|
Build new event from organizer input | Organizer |
Save event | Event |
Ensure unique event ID | EventRepository |

| MapService |  |
| :--- | :---: |
| RESPONSIBILITIES: | COLLABORATORS:|
Convert join locations into map markers | WaitingList |
Provide map-ready data for organizer | Organizer |

| PosterService |  |
| :--- | :---: |
| RESPONSIBILITIES: | COLLABORATORS:|
Upload poster | Organizer |
Update/replace poster | Event |
Validate poster format/size | Poster |



