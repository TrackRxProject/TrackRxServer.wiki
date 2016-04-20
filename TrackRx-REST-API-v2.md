### Introduction
The TrackRx system relies on a REST API for handling requests from desktop and mobile apps and from a pill bottle. The **TrackRx RESTful API v1** is described in the table below.

### API
| HTTP Method | URI | Client | Response Type | Description |
| ----------- | --- | -------| ------------- | ----------- |
| GET | /prescription/\<uuid\>/interval | Bottle | Text | The time interval for this prescription, returned in as hh.mm |
| PUT | /adherence/\<uuid\> | Bottle | Text | Send a bitvector representing medication history |
| POST | /prescription/\<uuid\>/activate | Bottle | Text | Activate a registered bottle |
| GET | /adherence/\<uuid\> | Mobile | JSON | Medication adherence history for patient |
| GET | /info/\<uuid\> | Mobile | JSON | Metadata about the current prescription (dosage, etc.) |
| GET | /prescription/\<uuid\>/activate | Mobile | JSON | If this prescription has been activated or not |
| PUT | /info/\<uuid\> | Desktop | JSON | Pharmacist has entered a new prescription |
| PUT | /auth/<uuid> | Phone | When a user authenticates the prescription with a keypad on mobile app |
| GET | /auth/<uuid> | Bottle | Checks if user has authenticated on their phone |


### Non-RESTful Considerations
Mobile app must be notified if the medication schedule changes.