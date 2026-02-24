
| WaitingListSystem |  |
| :--------------| :---------------|
| Responsibility: | Collaborators: |
| Add entrant to the waiting list | Entrant  |
| Remove entrant from the waiting list | Event  |
| Store the list of entrants for an event | GeoLocationPolicy |
| Provide other entrants a chance to be selected when a selected entrant declines an invitation |  |
| Provide the total number of entrants on the waiting list |  |
| Store join location (if enabled) |  |
| Enforce optional capacity limit |  |

| Profile |  |
| :--------------| :---------------|
| Responsibility: | Collaborators: |
| Store personal information such as name, email and phone number | Entrant  |
| Update personal information |  |
| Delete the user profile |  |

| InvitationSystem |  |
| :--------------| :---------------|
| Responsibility: | Collaborators: |
| Send invitations to entrants | Entrant  |
| Allow entrants to accept invitations | Event  |
| Allow entrants to decline invitations |  |
| Store invitation details (such as accepted or declined) for entrants |  |
| Record when an entrant declines an invitation |  |

| LotterySystem |  |
| :--------------| :---------------|
| Responsibility: | Collaborators: |
| Store lottery selection criteria or guidelines | Entrant  |
| Provide entrants with this information | Event |

| GeoLocationPolicy |  |
| :--------------| :---------------|
| Responsibility: | Collaborators: |
| Store whether geolocation is required | Event  |
| Validate location requirement when joining waiting list | WaitingList |

| Registration |  |
| :--------------| :---------------|
| Responsibility: | Collaborators: |
| Create registration for entrant | Event  |
| Prevent duplicate registration | Entrant |
| Store registration status | RegistrationPeriod |

| RegistrationPeriod |  |
| :--------------| :---------------|
| Responsibility: | Collaborators: |
| Store start and end time | Event  |
| Validate start < end | Organizer |
| Check if registration is open | Registration |