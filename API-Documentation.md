**Tentative documentation will require testing for some APIs (which will be done as the environment setup is complete)**

## User
**`GET /users`**
- Lists all active users
- No request body or parameters are required

**`GET /user/:id`**
- Gets user specified by user ID
- User ID is specified by the URI parameter 
    - E.g., "GET {findmy}/user/12345"

**`POST /user`**
- Creates a user with specified metadata
- User data (information) is specified by the request body
    - E.g., JSON object of User (see [user object](https://github.com/321-PoM/findmy/wiki/Backend#user-object)) as the body of the request
    - All fields should be present (except ID) for sanity when creating a new user; however, these are the default values
        - premiumStatus: `False`
        - createdAt: `Now()`
        - isActive: `True`
        - isDeleted `False` 

**`PUT /user/:id`**
- Updates an existing user specified by user ID with specified data
- User ID is specified by the URI parameter
- Updated fields are specified by the request body
    - E.g., "PUT {findmy}/user/12345", `Request.body` = `{premiumStatus: True}`

**`DELETE /user/:id`**
- Deletes a user specified by user ID
- User ID is specified by the URI parameter
    - E.g., "DELETE {findmy}/user/12345"

## POI
**`GET /pois`**
- Lists all POIs in the database that are not `isDeleted`
- No request parameter or body is required
- Returns the POIs as well as the associated image and user that owns the POI

**`GET /poi/:id`**
- Gets a single POI specified by the POI ID
- POI ID is specified by the URI parameter
- E.g., "GET {findmy}/poi/12345"
- Returns the POI as well as the associated image and user that owns the POI

**`GET /filteredPois/:longitude/:latitude/:poiType/:distance`**
- Gets all filtered (same category) POIs within a distance (i.e, radius) from the specified longitude and latitude
    - `Longitude` and `latitude` are in decimal degrees, that is, it is in +/- and not N/S, W/E.
    - `poiType` defines the category the POI should be in, such as `microwave` or `bathroom`
    - `distance` is the radius at which you want POIs that are inclusive of that range, in meters
    - E.g., "GET {findmy}/filteredPois/12.434/154.2314/microwave/500" finds the microwave POIs within 500m from the specified longitude, latitude

**`POST /poi`**
- Creates a POI with specified metadata
- POI data (information) is specified by request body
    - E.g., JSON object of POI (see [POI object](https://github.com/321-PoM/findmy/wiki/Backend#poi-object)) as the body of the request
    - All fields should be present (except ID) for sanity when creating a new POI; however, these are the default values
        - isDeleted `False` 

**`PUT /poi/:id`**
- Updates an existing POI specified by POI ID with specified data
- POI ID is specified by the URI parameter
- Updated fields are specified by the request body
    - E.g., "PUT {findmy}/poi/12345", `Request.body` = `{ownerId: 1122}` 
    - The above could represent a case where POI 12345 has been transferred (via marketplace) to user 1122

**`DELETE /poi/:id`**
- Deletes a POI specified by POI ID
- User ID is specified by the URI parameter
    - E.g., "DELETE {findmy}/poi/12345"


