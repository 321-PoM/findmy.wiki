# Design Pattern
[MVC](https://learn.microsoft.com/en-ca/aspnet/core/mvc/overview?view=aspnetcore-7.0&WT.mc_id=dotnet-35129-website)

# [Modules](https://github.com/321-PoM/findmy/wiki/Modules)
## User
### User Object
```
model User {
  id               Int      @id @default(autoincrement())
  avatar           String   @db.VarChar(255)
  biography        String   @db.VarChar(255)
  reliabilityScore Int
  premiumStatus    Boolean  @default(false)
  createdAt        DateTime @default(now())
  updatedAt        DateTime @updatedAt
  isActive         Boolean  @default(true)
  isDeleted        Boolean  @default(false)
  poi              poi[]
}
```
- Use userid to query for a user's wallet and friends list
- Storage url of the user's profile picture can be in metadata or in its own field? (pls decide)
- Use userid in quering for POI, which can be:
    - made by (userid)
    - owned by (userid)

### User Methods
`GET /user`
```
param: {
    authToken: 'string'
}
returns: {
    body: {userObject}      // as listed above
}
```
- assumes user already exists
- authenticate user with their corresponding google token
- returns the user object that represents user

`POST /user` 
- **N/A**
- In the front end, do we just want to force users to sign in with their google account
    - Then we can just call `createUser` in the backend if we notice a google account is new

`PUT /user`
```
param: {
    userid: 'string',
    field: 'string',        // must correspond to one of the fields in userobject
    input: 'string'         // conver this to whatever type that is demanded by the field
                            // for metadata, enter a json string(?) 
}
returns: {
    success: true           // or err
}
```
- Update user object fields with new info

`DELETE /user`
```
param: {
    userid: 'string'
}
return: {
    success: true           // or err
}
```
- Delete a user lol
- Should there be some logic to handle the authToken? don't know how that'll work

### Reliability Score Methods
`GET /user/rscore`
```
param: {
    userid: 'string'
}
```
- calculated based on POIs user created and POIs user has reviewed?

### Friend List Methods
`GET /user/friend`
```
param: {
    userid: 'string' 
}
returns: {
    friend1: 'userid',
    friend2: 'userid',
    ...
}
```
- allow `GET /user/friend?limit=MAX`, where `MAX` is the max number of userid (friends) to return
- if not specified, `MAX=20`, this can be set arbitrarily

`POST /user/friend`
- **NOTE**: not sure whether adding a friend should be POST or PUT
    - since we are *updating* the friend list
    - but we are *creating* a friend request
```
param: {
    userid: 'string'        // friend to send request to
}
returns: {
    success: true           // or err? 
}
```
- Need to decided how to handle if user is already a friend

`PUT /user/friend`
```
param: {
    userid: 'string'        // userid of person who sent request
    accept: bool            // true of false
}
returns: {
    success: true           // true or err
}
```

`DELETE /user/friend`
```
param: {
    userid: 'string'
}
returns: {
    success: true           // true or err
}
```
- removes friend from friend list

## POI
### POI Object
```
model Image {
  id    Int    @id @default(autoincrement())
  url   String
  poi   poi    @relation(fields: [poiId], references: [id])
  poiId Int
}

enum PoiStatus {
  unlisted
  verfied
  private
}

model poi {
  id          Int       @id @default(autoincrement())
  latitude    String    @db.VarChar(31)
  longitudes  String    @db.VarChar(31)
  category    String    @db.VarChar(255)
  status      PoiStatus
  description String    @db.VarChar(255)
  image       Image[]
  owner       User      @relation(fields: [ownerId], references: [id])
  ownerId     Int
  rating      Int
  isDeleted   Boolean   @default(false)
}
```
- Not sure how the data lake works but I'm assuming kinda like S3 bucket style (where you can use a link to grab the stored item?)

### POI Methods
`GET /poi`
```
param: {
    filter: {
        ownerid:
        latlng:
        category:
        status:
        rating: 
    }
}
returns: {

}
```
- I'm not sure how the filtering will be done right now

`POST /poi`
```
param: {
    latlng: {long, long},   // required
    category: string,       // required
    ownerid: string,        // required
    metadata: {             // optional
        description:    
        image:          
    }
}
returns: {
    poiid: string
}
```
- rating, status, poiid, will be generated

`PUT /poi`
```
param: {
    poiid: 'string',
    input: {
        latlng:             // all optional
        rating:
        category:
        status:
        ownerid:
        metadata:
    }
}
returns: {
    success: true           // or err
}
```
- I think we will need a module for rating

`DELETE /poi`
```
param: {
    poiid: string
}
returns: {
    success: true           // or err
}
```
- delete a poi

## Review
### Review Object
```
model review {
  userId           Int       @id @default(autoincrement())
  poiId            Int       @id @default(autoincrement())
  rating           Int
  description      String    @db.VarChar(255)
  reliabilityScore Int
  createdAt        DateTime  @default(now())
  isDeleted        Boolean   @default(false)
}
```
## Market
### Market Object
```
model Market {
  id        Int      @id @default(autoincrement())
  name      String   @db.VarChar(255)
  price     Float
  seller    User     @relation(fields: [sellerId], references: [id])
  sellerId  Int
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
  isActive  Boolean  @default(true)
  isDeleted Boolean  @default(false)
}

```
### Listing Methods
`GET /market`
```
param: {

}
returns: {

}
```
- similar to get POI, I'm not sure how the filtering will work

`POST /market`
```
param: {
    poiid: 'string',
    minprice: int,              // required
    maxprice: int,              // optional
    userid: 'string'            // required - owner of listing
}
returns: {
    success: true               // or err
}
```
- creates a listing of a poi on the marketplace
- maxprice is the buyout price
- status will be set to open upon creation of listing

`POST /market`
```
param: {
    poiid: 'string'             // functions effectively as a listing id
    input: {
        ...                     // any field with new input will be updated
                                // any field without new input remains unchanged
    }
}
returns: {
    success: true               // or err
}
```
- do not update status with this call
- update price or listing description

`DELETE /market`
```
param: {
    poiid: 'string'
    newstat: 'string'           // update to sold or closed
                                // if sold, backend will ensure poi transfers user
    newowner: 'string'          // poiid of new owner, required if newstat == sold
}
returns: {
    newowner: 'string'          // poiid of new owner
    success: true               // or err
}
```
- closes a listing
- can be successful listing sold, or listing removed