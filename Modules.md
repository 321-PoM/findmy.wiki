# MVC

## Model 
Assume it's ORM
We should consider the model-side to be a complete wrapper for the databases, all business logic should be contained in the corresponding controller. 

**Refine as needed**

- PoI (Super)
    - UUID
    - Location
    - Rating
    - Description
    - Category (Microwave, Toilet, etc.)
- UnverifiedPoI (Inherited)
    - Verification Score (when the verification score updated above a threshold, callback to create a PublicPoI from it)
- PublicPoI (Inherited, should have root from UnverifiedPoI)
    - 
- PrivatePoI (Inherited)
    - ViewableUser
    - Owner
- MyPoI (Inherited, Marketplace)
    - Owner
    - Price
    
- Rating (Attribute of PoI, but complex enough to be its own model)
- User (Super)
    - MapBux
    - Google Account (Contains UUID)
    - Bio
    - Username
- FreeUser (Inherited)
- PremiumUser (Inherited)
    - Friends (should also be PremiumUser)

- Transaction

## View
API handler. Or the very first interface that interacts with the frontend.

## Controller
Contains main logic such as computation, dependency, and error handling

- PoIController
- RatingController
- UserController
- MarketplaceController (TODO - Consider whether a marketplace model is feasible)
- TransactionController
