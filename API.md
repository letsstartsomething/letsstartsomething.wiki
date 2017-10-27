## Auth

`signup` and `login` requests are prefaced with `/auth` as in `/auth/login`

###  signup:

`/signup` POST

#### Parameters

| param |   description   | data type | examples | required |
|------------|-----------|------------|-----------|-----------|
| __name__  |  The user's first name as input by the user   | String | "Jake" | true |
| __password__  |  The user's desired password as input by the user   | String | "writer123" | true |
| __email__  |  The user's email address as input by the user |  String  | "brianG@random.edu" | true |

#### Example JSON

##### Request Format

```JSON
{
   "name": "Brian Johnson",
   "email": "brianG@random.edu",
   "password": "writer123"
}
```

##### Response Format
`success status: 201`
`failure status: 422, email taken`
```
{
   "message": "success",
   "token": jwt.decode => {
     "userId": "2345g235463bv456",
     "name" : "Brian Johnson"
     }
}
```

`/login` POST

#### Parameters

| param |   description   | data type | examples | required |
|------------|-----------|------------|-----------|-----------|
| __password__  |  The user's desired password as input by the user   | String | "writer123" | true |
| __email__  |  The user's email address as input by the user |  String  | "brianG@random.edu" | true |

#### Example JSON

##### Request format

```JSON
{
   "email": "brianG@random.edu",
   "password": "writer123"
}
```

##### Response format

```
{
   "message": "success",
   "token": jwt.decode => {
     "userId": "2345g235463bv456",
     "name" : "Brian Johnson"
     }
}
```


## API

#### All routes are prefaced with `/api`

### Plans

`/plan` POST

#### Parameters

| param |   description   | data type | examples | required |
|------------|-----------|------------|-----------|-----------|
| __userId__ |  The userId of the user who created the plan | String | "vw45346b7b3467" | true |
| __title__  |  A title given to the plan by the user  |  String  | "Weekend getaway" | true |
| __description__  |  A description of the plan by the user  |  String  | "This is an opportunity to..." | false |
| __imageUrl__  |  An image URL to use as the plan thumbnail  |  String  | "http://awaywego-app.com/img/me.jpg" | false |
| __tags__  |  A list of related keywords  |  Array  | ["hiking", "outdoors", "food"] | false |
| __members__  |  A list of userIds including owner  |  Array  | ["563gv456", "345f6", "fo3cf453bv54od"] | false |

#### Request Format
```JSON
{
  "planId": "v3456yv456v46",
  "label": "Weekend getaway",
  "description": "This is an opportunity to...",
  "imageUrl": "http://awaywego-app.com/img/me.jpg",
  "tags": ["hiking", "outdoors", "food"],
  "members": ["563gv456", "345f6", "fo3cf453bv54od"]
}

```
### Response Format

`status: 201`
```JSON
{
  "planId": "v3456yv456v46"
}
```



`/plan` GET
w/ token, returns ALL plans created by this user


#### Parameters

| param |   description   | data type | examples | required |
|------------|-----------|------------|-----------|-----------|
| __userId__ |  The userId of the user who created the plan | String | "vw45346b7b3467" | true |


#### Request Format
```JSON
{
  "planId": "v3456yv456v46",

}

```
### Response Format

`status: 200`
```JSON
{
  "planId": "v3456yv456v46"
}
```

- [ ] put to add a member
- [ ] put to remove a member


`/plan/:planid` PUT

#### Parameters

| param |   description   | data type | examples | required |
|------------|-----------|------------|-----------|-----------|
| __title__  |  A title given to the plan by the user  |  String  | "Weekend getaway" | false |
| __description__  |  A description of the plan by the user  |  String  | "This is an opportunity to..." | false |
| __imageUrl__  |  An image URL to use as the plan thumbnail  |  String  | "http://awaywego-app.com/img/me.jpg" | false |
| __tags__  |  A list of related keywords  |  Array  | ["hiking", "outdoors", "food"] | false |

#### Request Format
```JSON
{
  "planId": "v3456yv456v46",
  "label": "Weekend getaway",
  "description": "This is an opportunity to...",
  "imageUrl": "http://awaywego-app.com/img/me.jpg",
  "tags": ["hiking", "outdoors", "food"],
}

```
### Response Format

`status: 200`
```JSON
{
  "planId": "v3456yv456v46"
}
```


### Events

`/event` POST

#### Parameters

| param |   description   | data type | examples | required |
|------------|-----------|------------|-----------|-----------|
| __title__ |  The title of the event given by the user | String | "Brian's Awesome BBQ" | true |
| __description__ |  A description of the event, given by the user | String | "We will be serving..." | true |
| __planId__  |  The planId to which this event belongs   | String | "e56bue765i457i56" | true |
| __startTime__  |  The time the event begins, entered by user   | String | "2016-05-18T16:00:00Z" | true |
| __endTime__  |  The time the event ends, entered by user   | String | "2016-05-18T16:00:00Z" | false |
| __imageUrl__  |  ...   | String | "..." | false |

#### Request format
```JSON
{
   "planId": "hg5687h5834657h6",
   "title": "John's best BBQ",
   "startTime": "2016-05-18T16:00:00Z",
   "endTime": "2016-05-18T16:00:00Z",
   "description": "We will have a ton of fun at this park...",
   "imageUrl"
}
```
#### Response format

`status: 201`
```JSON
{
   "eventId": "r4gv23546345654"
}
```

### Events

`/event/:eventid` PUT

#### Parameters

| param |   description   | data type | examples | required |
|------------|-----------|------------|-----------|-----------|
| __title__ |  The title of the event given by the user | String | "Brian's Awesome BBQ" | false |
| __description__ |  A description of the event, given by the user | String | "We will be serving..." | false |
| __startTime__  |  The time the event begins, entered by user   | String | "2016-05-18T16:00:00Z" | false |
| __endTime__  |  The time the event ends, entered by user   | String | "2016-05-18T16:00:00Z" | false |
| __imageUrl__  |  ...   | String | "..." | false |

#### Request format
```JSON
{
   "planId": "hg5687h5834657h6",
   "title": "John's best BBQ",
   "startTime": "2016-05-18T16:00:00Z",
   "endTime": "2016-05-18T16:00:00Z",
   "description": "We will have a ton of fun at this park...",
   "imageUrl": "http://..."
}
```
#### Response format

`status: 201`
```JSON
{
   "eventId": "r4gv23546345654"
}
```

`/event/:eventid/upvote` PUT

`/event/:eventid/downvote` PUT

`/event/:eventid/promote` PUT
* Makes an idea an event and adds it to the itinerary.

`/events/:planid` GET 

## Groups

`/group/:eventid` PUT

### Parameters

| param |   description   | data type | examples | required |
|------------|-----------|------------|-----------|-----------|
| __title__ |  The title of the event given by the user | String | "Brian's Awesome BBQ" | false |
| __description__ |  A description of the event, given by the user | String | "We will be serving..." |

### Fields
| param |   description   | data type | examples | required |
|------------|-----------|------------|-----------|-----------|
| ***_id*** |  Id representing this specific group | String | "354673bv46736bv" | true |
| __userId__  |  The id of the user who created the Group   | String | "wv4w4674w65b4" | true |
| __members__ |  A list of group member userIds including owner | Array | ["w3er9gw4eg", "wer673twe", "w6h4t"] | true |

### Example request
```JSON
{
   "id": "436587h345864",
   "title": "da best grup evr",
   "userId": "56890o6578m578",
   "members": ["w3er9gw4eg", "wer673twe", "w6h4t"]
}
```


`/group/:groupid/adduser` PUT
`/group/:groupid/removeuser` DELETE

*** 

## Expenses

`/api/expenses/:planid` GET


### Fields
| param |   description   | data type | examples | required |
|------------|-----------|------------|-----------|-----------|
| ***_id*** |  Id representing this specific expense | ObjectId | "354673bv46736bv" | true |
| __userId__  |  The id of the user who created the expense  | String | "wv4w4674w65b4" | true |
| __transactions__ |  A list of transactionIds  | Array | ["w3er9gw4eg", "wer673twe", "w6h4t"] | true |

### Example response
```JSON
[
  {
     "id": "436587h345864",
     "title": "da best grup evr",
     "userId": "56890o6578m578",
     "members": ["w3er9gw4eg", "wer673twe", "w6h4t"]
  },
  {
     "id": "436587h345864",
     "title": "da best grup evr",
     "userId": "56890o6578m578",
     "members": ["w3er9gw4eg", "wer673twe", "w6h4t"]
  }
]
```
