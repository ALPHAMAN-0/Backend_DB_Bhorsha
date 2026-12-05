# C4 Level 4: Code, core domain model

This level shows the core entities of the data access library and how they relate. It is for developers who change the rules or the mapping. Only the main fields are shown, and only the ones that the entity files declare. The full list of columns is in `db/init/01_schema.sql`.

```mermaid
classDiagram
    class User {
        +int id
        +string fullName
        +string phone
        +string email
        +string passwordHash
        +UserRole role
        +boolean isActive
    }
    class DriverProfile {
        +int userId
        +string licenceNo
        +DriverVerification verification
        +DriverStatus status
    }
    class Vehicle {
        +int id
        +VehicleType type
        +string regNo
        +int seats
        +Date deletedAt
    }
    class FareRule {
        +int id
        +VehicleType vehicleType
        +number basePaisa
        +number perKmPaisa
        +number ceilingBasePaisa
        +number ceilingPerKmPaisa
        +int shareDiscountBps
    }
    class Ride {
        +int id
        +VehicleType vehicleType
        +boolean isShared
        +int seatsTotal
        +int seatsFree
        +RideStatus status
        +int version
    }
    class RidePassenger {
        +int id
        +int seats
        +PassengerStatus status
        +number lockedFarePaisa
        +number ceilingPaisa
        +PricingSnapshot pricingSnapshot
    }
    class JoinRequest {
        +int id
        +JoinInitiator initiatedBy
        +int seats
        +number quotedFarePaisa
        +number ceilingPaisa
        +JoinRequestStatus status
    }

    User "1" --> "0..1" DriverProfile : is a driver
    DriverProfile "1" --> "0..*" Vehicle : owns
    DriverProfile "1" --> "0..*" Ride : drives
    Vehicle "1" --> "0..*" Ride : used on
    Ride "1" *-- "0..*" RidePassenger : carries
    User "1" --> "0..*" RidePassenger : rides as
    RidePassenger "1" --> "0..1" JoinRequest : came from
```

The entity files also define the rating, support case, strike, appeal, route offer and audit log classes. They follow the same pattern and are listed in [C4 Level 3](03-component.md).

**Notes on the model**

- Money fields are `bigint` paisa, read through `paisaTransformer` ([ADR-0005](../04-adr/0005-store-money-as-integer-paisa.md)).
- `passwordHash` (`users`) and `pickupPin` (`ride_passengers`) have `select: false`, so they are not returned by default.
- `version` on `Ride` is the optimistic lock used by the conditional updates ([ADR-0007](../04-adr/0007-use-conditional-updates-for-concurrency-control.md)).

**Evidence:** `src/database/entities/user.entity.ts`, `driver-profile.entity.ts`, `vehicle.entity.ts`, `fare-rule.entity.ts`, `ride.entity.ts`, `ride-passenger.entity.ts`, `join-request.entity.ts`, `db/init/01_schema.sql`.
