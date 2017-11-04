## Plan in Plans collection

### Fields
| param |   description   | data type | examples | required |
|------------|-----------|------------|-----------|-----------|
| ***_id*** |  Id representing this specific plan | String | "354673bv46736bv" | true |
| __userId__ |  The userId of the user who created the plan | String | "vw45346b7b3467" | true |
| __label__  |  A title/label given to the plan by the user  |  String  | "Weekend getaway" | true |
| __description__  |  A description of the plan by the user  |  String  | "We will have a chance to..." | false |

### Example Plan entry
```JSON
{
  "_id": "2340k728234jjf87",
  "userId": "3vg5980u34cvg5",
  "startDate": "2016-05-18T16:00:00Z",
  "endDate": "2016-05-18T16:00:00Z",
  "members": [],

}
```
members is Ref to userIds. `populate`


## Event in Events collection

### Fields
| param |   description   | data type | examples | required |
|------------|-----------|------------|-----------|-----------|
| __label__ |  The name of the event given by the user | String | "Brian's Awesome BBQ" | true |
| __description__ |  A description of the event, given by the user | String | "We will be serving..." | true |
| __planId__  |  The planId to which this event belongs   | ObjectId | "e56bue765i457i56" | true |
| __startTime__  |  The time the event begins, entered by user   | String | "2016-05-18T16:00:00Z" | true |
| __endTime__  |  The time the event ends, entered by user   | String | "2016-05-18T16:00:00Z" | true |
| __status__  |  The status of the event   | String | "idea" , "itinerary", "closed" | true |
| __upVotes__  |  List of ids of users who upvoted   | Array of ObjectIds | ["563gv456", "345f6", "fo3cf453bv54od"] | true |
| __downVotes__  |  List of ids of users who downvoted   | Array of ObjectIds | ["563gv456", "345f6", "fo3cf453bv54od"] | true |

### Example Event entry
```JSON
{
   "id": "uehg5wu346ertuet",
   "planId": "hg5687h5834657h6",
   "label": "John's best BBQ",
   "startTime": "2016-05-18T16:00:00Z",
   "endTime": "2016-05-18T16:00:00Z",
   "description": "We will have a ton of fun at this park...",
   "status": "idea",
   "upVotes": [],
   "downVotes": []
}
```

## User is Users Collection

### Fields
| param |   description   | data type | examples | required |
|------------|-----------|------------|-----------|-----------|
| ***_id*** |  Id representing this specific user | String | "354673bv46736bv" | true |
| __password__  |  The user's password as input by the user   | String | "wv4w4674w65b4" | true |
| __email__  |  The user's email as input by the user |  String  | "brianG@random.edu" | true |
| __name__ |  The user's name as input by the user | String | "Brian Griffin" | false |
| __phone__  |  The user's phone number as input by the user   | String | "555-235-1234" | false |
| __address__  |  The user's address as input by the user |  String  | "31 Spooner Street" | false |

### Example User entry
```JSON
{
   "password": "writer123",
   "email": "brianG@random.edu",
   "name": "Brian Griffin",
   "phone": "555-235-1234",
   "address": "31 Spooner Street",
   "friends": ["g34573bv47u", "3v547ub", "345b7"],
   "group": ["34b75", "376b", "3b46753"],
}
```

## Group in Groups Collection

### Fields
| param |   description   | data type | examples | required |
|------------|-----------|------------|-----------|-----------|
| ***_id*** |  Id representing this specific group | String | "354673bv46736bv" | true |
| __userId__  |  The id of the user who created the Group   | String | "wv4w4674w65b4" | true |
| __friendUserId__ |  A list of group member userIds including owner | Array | ["w3er9gw4eg", "wer673twe", "w6h4t"] | true |

### Example Group entry
```JSON
{
   "id": "436587h345864",
   "title": "da best grup evr",
   "userId": "56890o6578m578",
   "members": ["w3er9gw4eg", "wer673twe", "w6h4t"]
}
```

## Friend in Friends Collection

### Fields
| param |   description   | data type | examples | required |
|------------|-----------|------------|-----------|-----------|
| ***_id*** |  Id representing this specific friend pairing | String | "354673bv46736bv" | true |
| __userId__  |  The id of the user who initiated the relationship   | String | "wv4w4674w65b4" | true |
| __friendUserId__ |  id of friend | String | "w3er9gw4eg" | true |
| __status__ |  status of the relationship as owned by the user of userId | String | "blocked", "invited", "accepted" | true |

### Example Friend entry
```JSON
{
   "id": "436587h345864",
   "userId": "56890o6578m578",
   "status": "invited"
}
```
## Expenses in Expenses Collection

### Fields
| param |   description   | data type | examples | required |
|------------|-----------|------------|-----------|-----------|
| ***_id*** |  Id representing this specific expense list | String | "354673bv46736bv" | true |
| __userId__  |  The id of the user who initiated the expense   | String | "wv4w4674w65b4" | true |
| __description__ |  description of the expense | String | "Dinner at Chez Plumeau" | true |
| __transactions__ |  A list of transaction ids | Array | "blocked", "invited", "accepted" | true |

### Example Expense entry
```JSON
{
   "id": "436587h345864",
   "userId": "56890o6578m578",
   "description": "Dinner at Chez Plumeau",
   "transactions": [ "56sdf78m578", "56sdf234578" ]
}
```

## Transaction in Transaction Collection

### Fields
| param |   description   | data type | examples | required |
|------------|-----------|------------|-----------|-----------|
| ***_id*** |  Id representing this specific expense list | String | "354673bv46736bv" | true |
| __from__  |  The id of the user who owes money  | ObjectId | "sadfsa31513" | true |
| __to__ |  The id of the person owed money | ObjectId | "23516135dsfa" | true |
| __expensesId__ |  The Id of the bill this transaction is a part of | ObjectId | "blocked", "invited", "accepted" | true |
| __status__ | Whether or not the transaction has been settled | String | "open", "settled" | true |


### Example transaction entry
```JSON
{
   "id": "436587h345864",
   "to": "56890o6578m578",
   "from": "5sdfwe578m578",
   "expensesId": "56sdf78m578",
   "status": "open"
}
```