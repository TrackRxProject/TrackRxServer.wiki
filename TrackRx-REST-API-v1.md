### Introduction
The TrackRx system relies on a REST API for handling requests from desktop and mobile apps and from a pill bottle. The **TrackRx RESTful API v1** is described in the table below.

### API
| HTTP Method | URI | Client | Description |
| ----------- | --- | -------| ----------- |
| GET | /prescription/\<uuid\>/interval | Bottle | The time interval for this prescription, returned in as hh.mm |
| POST | /adherence/\<uuid\> | Bottle | Send a bitvector representing medication history |
| POST | /prescription/\<uuid\>/activate | Bottle | Activate a registered bottle |
| GET | /adherence/\<uuid\> | Mobile | Medication adherence history for patient |
| GET | /info/\<uuid\> | Mobile | Metadata about the current prescription (dosage, etc.) |
| GET | /prescription/\<uuid\>/activate | Mobile | If this prescription has been activated or not |
| PUT | /info/\<uuid\> | Desktop | Pharmacist has entered a new prescription |

### Non-RESTful Considerations
Mobile app must be notified if the medication schedule changes.