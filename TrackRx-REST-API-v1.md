### Introduction
The TrackRx system relies on a REST API for handling requests from desktop and mobile apps and from a pill bottle. The **TrackRx RESTful API v1** is described in the table below.

### API
| HTTP Method | URI | Client | Description |
| ----------- | --- | -------| ----------- |
| GET | /prescription/\<uuid\> | Bottle | The time interval for this prescription, returned in as hh.mm |
| PATCH | /adherence/\<uuid\> | Bottle | Send a bitvector representing medication history |
| POST | /activate/\<uuid\> | Bottle | Activate a registered bottle |
| GET | /adherence/\<uuid\> | Mobile | Medication adherence history for patient |
| GET | /info/\<uuid\> | Mobile | Metadata about the current prescription (dosage, etc.) |
| GET | /activate/\<uuid\> | Mobile | If this prescription has been activated or not |
| POST | /info/\<uuid\> | Desktop | Pharmacist has entered a new prescription |

### Non-RESTful Considerations
Mobile app must be notified if the medication schedule changes.