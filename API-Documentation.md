# OrtaBrothers.com API Documentation

The following are the APIs associated.

| API End Point    | Description  |
| -------------    | -------------| 
| /quote           | Calculates quote and sends to OB. |
| /contact         | Handles the form at /contact |

## API: /quote

The email body is formatted on the Front-End React application.  The following are included as part of an email's body.

| Field                 | Type            | Front-End        | Display       |
| -------------         | -------------   | -------------    | ------------- |
| full_name             | String          | Textbox          | First & Last Name |
| email                 | String          | Textbox          | E-Mail |
| phone_number          | String          | Textbox          | Phone Number |
| 3RoomsAndHallways     | Boolean         | Checkbox         | 3 Rooms & Hallways (no charge for hallways) |
| eachBedroomAfter3     | Integer         | 0-10 Drop Down   | Each Bed Room After Three (any size) |
| largeRooms            | Integer         | 0-10 Drop Down   | Living / Dining / Family / Loft (large rooms) |
| masterBedroomsAndBath | Integer         | 0-10 Drop Down   | Master Bedrooms with Bath |
| staircase             | Integer         | 0-20 Drop Down   | Staircase (per step) |
| areaRug               | Integer         | 0-20 Drop Down   | Area Rug (per rug) |
| HC3rooms              | Boolean         | Checkbox         | Heavy Cleaning (3 rooms) |
| HCAddRoom             | Integer         | 0-10 Drop Down   | Each Additional Room |
| HCAddLargeRoom        | Integer         | 0-10 Drop Down   | Each Additional Large Room |
| DCAnySizeRoom         | Integer         | 0-10 Drop Down   | Any Size Room (RX-20) Each |
| message               | String          | TextArea         | Have a question?  Please let us know! |

### Email Body Example

An example of an email received by OB.

***

Full name: Duane Leem<br />
Phone number: 925-123-1234<br />
Email address: duane@leemtek.com<br />
Date: April 25, 2018, 6:01 pm
 
Message: I have a family room, and just the master bedroom and stairs need to be done.
 
**Basic Cleaning**<br />
3 Rooms & Hallways:<br />
Each Bed Room After Three (any size): 0<br />
Living / Dining / Family / Loft (large rooms): 0<br />
Master Bedrooms with Bath: 0<br />
Staircase: 0<br />
Area Rug: 0
 
**Heavy Cleaning**<br />
Heavy Cleaning (3 rooms):<br />
Each Additional Room: 0<br />
Each Additional Large Room: 0<br />
 
**Deep Cleaning**<br />
Any Size Room (RX-20): 0
 
**Quote Cost: $0**

***

