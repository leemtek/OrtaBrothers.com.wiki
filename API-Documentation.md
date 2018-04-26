# OrtaBrothers.com API Documentation

The following are the APIs associated.

| API End Point    | Description  |
| -------------    | -------------| 
| /quote           | Calculates quote and sends to OB. |
| /contact         | Handles the form at /contact |

## API: /quote

The body format is in JSON and has the following attributes.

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



