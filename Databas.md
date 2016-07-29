### Diagram
Nedan är en bild över databasen som är en MS SQL Server 2014 databas. De rödmarkerade tabellerna har ännu inte implementerats i back- eller frontend. [Klicka här för en större version av bilden](https://raw.githubusercontent.com/johnnypesola/1DV42E-practical-ionic/backend-auth-new/DatabaseDiagrams/db_diagram.png)

![Databas diagram](https://raw.githubusercontent.com/johnnypesola/1DV42E-practical-ionic/backend-auth-new/DatabaseDiagrams/db_diagram.png)

### Booking
|Kolumn|Datatyp|Värde|Övrigt|
|----|----|-------|------|
|BookingId|int||(pk)|
|BookingTypeId|smallint||(fk)|
|CustomerId|int||(fk)|
|NumberOfPeople|smallint|||
|Discount|decimal|3,2||
|Notes|varchar|200||
|CalculatedBookingPrice|decimal|12,2||
|CreatedByUserId|int||(fk)|
|ModifiedByUserId|int||(fk)|
|ResponsibleUserId|int||(fk)|
|StartTime|smalldatetime|||
|EndTime|smalldatetime|||
|CreatedTime|smalldatetime|||
|ModifiedTime|smalldatetime|||

### BookingType
|Kolumn|Datatyp|Värde|Övrigt|
|----|----|-------|------|
|BookingTypeId|smallint||(pk)|
|Name|varchar|50||
|HasLocation|bit|||
|MinutesMarginBeforeBooking|smallint|||
|MinutesMarginAfterBooking|smallint|||

### BookingTypeHasLocation
|Kolumn|Datatyp|Värde|Övrigt|
|----|----|-------|------|
|BookingTypeId|smallint||(pk)(fk)|
|LocationId|smallint||(pk)(fk)|
|FurnituringId|smallint||(fk)|

### BookingTypeHasMeal
|Kolumn|Datatyp|Värde|Övrigt|
|----|----|-------|------|
|BookingTypeId|smallint||(pk)(fk)|
|MealId|smallint||(pk)(fk)|

### BookingTypeHasResource
|Kolumn|Datatyp|Värde|Övrigt|
|----|----|-------|------|
|BookingTypeId|smallint||(pk)(fk)|
|ResourceId|int||(pk)(fk)|
|ResourceCount|int|||

### Customer
|Kolumn|Datatyp|Värde|Övrigt|
|----|----|-------|------|
|CustomerId|int||(pk)|
|CustomerNumber|varchar|11||
|Name|varchar|50||
|Address|varchar|40||
|PostNumber|varchar|6||
|City|varchar|30||
|EmailAddress|varchar|50||
|PhoneNumber|varchar|20||
|CellPhoneNumber|varchar|20||
|ParentCustomerId|int||(fk)|
|ImageSrc|varchar|50||
|Notes|varchar|200||

### Furnituring
|Kolumn|Datatyp|Värde|Övrigt|
|----|----|-------|------|
|FurnituringId|int||(pk)|
|Name|varchar|50||

### Location
|Kolumn|Datatyp|Värde|Övrigt|
|----|----|-------|------|
|LocationId|int||(pk)|
|Name|varchar|50||
|MaxPeople|smallint|||
|GPSPosition|geography|||
|ImageSrc|varchar|50||
|BookingPricePerHour|decimal|12,2||
|MinutesMarginBeforeBooking|smallint|||
|MinutesMarginAfterBooking|smallint|||
|ParentLocationId|int||(fk)|

### LocationBooking
|Kolumn|Datatyp|Värde|Övrigt|
|----|----|-------|------|
|LocationBookingId|int||(pk)|
|BookingId|int||(fk)|
|Provisional|bit|||
|LocationId|int||(fk)|
|FurnituringId|int||(fk)
|StartTime|smalldatetime|||
|EndTime|smalldatetime|||
|NumberOfPeople|smallint|||
|CalculatedBookingPrice|decimal|12,2||

### LocationFurnituring
|Kolumn|Datatyp|Värde|Övrigt|
|----|----|-------|------|
|LocationId|int||(pk)(fk)|
|FurnituringId|smallint||(pk)(fk)|
|MaxPeople|int|||

### Meal
|Kolumn|Datatyp|Värde|Övrigt|
|----|----|-------|------|
|MealId|smallint||(pk)|
|Name|varchar|50||
|ImageSrc|varchar|50||

### MealBooking
|Kolumn|Datatyp|Värde|Övrigt|
|----|----|-------|------|
|MealBookingId|int||(pk)|
|BookingId|int||(fk)|
|Provisional|bit|||
|MealId|smallint||(fk)|
|MealCount|smallint|||
|LocationId|int||(fk)|
|DeliveryAddress|varchar|200||
|StartTime|smalldatetime|||
|EndTime|smalldatetime|||
|Notes|varchar|200||

### MealHasProperty
|Kolumn|Datatyp|Värde|Övrigt|
|----|----|-------|------|
|MealId|smallint||(pk)(fk)|
|MealPropertyId|smallint||(pk)(fk)|

### MealProperty
|Kolumn|Datatyp|Värde|Övrigt|
|----|----|-------|------|
|MealPropertyId|smallint||(pk)|
|Name|varchar|50||

### PayMethod
|Kolumn|Datatyp|Värde|Övrigt|
|----|----|-------|------|
|PayMethodId|smallint||(pk)|
|Name|varchar|50||

### Resource
|Kolumn|Datatyp|Värde|Övrigt|
|----|----|-------|------|
|ResourceId|int||(pk)|
|Name|varchar|50||
|Count|smallint|||
|ImageSrc|varchar|50||
|BookingPricePerHour|decimal|12,2||
|MinutesMarginBeforeBooking|smallint|||
|MinutesMarginAfterBooking|smallint|||
|WeekEndCount|smallint|||

### ResourceBooking
|Kolumn|Datatyp|Värde|Övrigt|
|----|----|-------|------|
|ResourceBookingId|int||(pk)|
|BookingId|int||(fk)|
|Provisional|bit||(fk)|
|ResourceId|int||(fk)|
|ResourceCount|smallint|||
|StartTime|smalldatetime|||
|EndTime|smalldatetime|||
|CalculatedBookingPrice|decimal|12,2||

### Role
|Kolumn|Datatyp|Värde|Övrigt|
|----|----|-------|------|
|RoleId|int||(pk)|
|Name|varchar|50||

### User
|Kolumn|Datatyp|Värde|Övrigt|
|----|----|-------|------|
|UserId|int||(pk)|
|UserName|varchar|50||
|FirstName|varchar|50||
|SurName|varchar|50||
|EmailAddress|varchar|50||
|PasswordHash|varchar|256||
|CellPhoneNumber|varchar|20||
|ImageSrc|varchar|50||
|AccessFailedCount|int|||
|LockoutEndDate|smalldatetime|||

### UserRole
|Kolumn|Datatyp|Värde|Övrigt|
|----|----|-------|------|
|UserId|int||(pk)(fk)|
|RoleId|int||(pk)(fk)|

# Stored Procedures
|Namn|Syfte|
|----|----|
|BookingCheckDays|Se om dagar innehåller bokningar (enkel info)|
|BookingCreate|Skapa bokningstillfälle|
|BookingDelete|Radera bokningstillfälle|
|BookingList|Lista bokningstillfällen|
|BookingListEmpty|Lista tomma bokningstillfällen|
|BookingUpdate|Uppdatera bokningstillfälle|
|BookingsForPeriod|Hämta bokningstillfällen för en period|
|BookingTypeCreate|Skapa bokningstyp|
|BookingTypeDelete|Radera bokningstyp|
|BookingTypeHasLocationCreate|Skapa lokal för bokningstyp|
|BookingTypeHasLocationDelete|Radera lokal för bokningstyp|
|BookingTypeHasLocationList|Lista lokaler för bokningstyp|
|BookingTypeHasLocationUpdate|Uppdatera lokal för bokningstyp|
|BookingTypeHasMealCreate|Skapa måltid för bokningstyp|
|BookingTypeHasMealDelete|Radera måltid för bokningstyp|
|BookingTypeHasMealList|Lista måltider för bokningstyp|
|BookingTypeHasMealUpdate|Uppdatera måltid för bokningstyp|
|BookingTypeHasResourceCreate|Skapa resurs för bokningstyp|
|BookingTypeHasResourceDelete|Radera resurs för bokningstyp|
|BookingTypeHasResourceList|Lista resurs för bokningstyp|
|BookingTypeHasResourceUpdate|Uppdatera resurs för bokningstyp|
|BookingTypeList|Lista bokningstyper|
|BookingTypeListSimple|Lista bokningstyper (enkel info)|
|BookingTypeUpdate|Uppdatera bokningstyp|
|CustomerCreate|Skapa kund|
|CustomerDelete|Radera kund|
|CustomerList|Lista kunder|
|CustomerListSimple|Lista kunder (enkel info)|
|CustomerUpdate|Uppdatera kund|
|FurnituringCreate|Skapa möblering|
|FurnituringDelete|Radera möblering|
|FurnituringList|Lista möbleringar|
|FurnituringUpdate|Uppdatera möblering|
|LocationBookedCheck|Kolla om lokal är bokad|
|LocationBookingCreate|Skapa lokalbokning|
|LocationBookingDelete|Radera lokalbokning|
|LocationBookingList|Lista lokalbokningar|
|LocationBookingsForPeriod|Lista lokalbokningar för period|
|LocationBookingUpdate|uppdatera lokalbokning|
|LocationCreate|Skapa lokal/plats|
|LocationDelete|Radera lokal/plats|
|LocationList|Lista lokaler/platser|
|LocationListSimple|Lista lokaler/platser (enkel info)|
|LocationsFreeForPeriod|Lista lokaler som är lediga för period|
|LocationUpdate|Uppdatera lokal|
|LocationFurnituringCreate|Skapa lokalmöblering|
|LocationFurnituringDelete|Radera lokalmöblering|
|LocationFurnituringList|Lista lokalmöbleringar|
|LocationFurnituringUpdate|Uppdatera lokalmöbleringar|
|MealBookingCreate|Skapa måltidsbokning|
|MealBookingDelete|Radera måltidsbokning|
|MealBookingList|Lista måltidsbokningar|
|MealBookingUpdate|Uppdatera måltidsbokning|
|MealCreate|Skapa måltid|
|MealDelete|Radera måltid|
|MealList|Lista måltider|
|MealUpdate|Uppdatera måltid|
|MealHasPropertyCreate|Skapa måltidsegenskaps-koppling|
|MealHasPropertyDelete|Radera måltidsegenskaps-koppling|
|MealHasPropertyList|Lista måltidsegenskaps-kopplingar|
|MealPropertyCreate|Skapa måltidsegenskap|
|MealPropertyDelete|Radera måltidsegenskap|
|MealPropertyList|Lista måltidsegenskaper|
|MealPropertyUpdate|Uppdatera måltidsegenskap|
|ResourceBookingCreate|Skapa resursbokning|
|ResourceBookingDelete|Radera resursbokning|
|ResourceBookingList|Lista resursbokningar|
|ResourceBookingsForPeriod|Visa resursbokningar för period|
|ResourceBookingUpdate|Uppdatera resursbokning|
|ResourceCreate|Skapa resurs|
|ResourceDelete|Radera resurs|
|ResourceList|Lista resurser|
|ResourceListSimple|Lista resurser (enkel info)|
|ResourceUpdate|Uppdatera resurs|
|ResourcesFreeForPeriod|Lista lediga resurser för period|
|RoleCreate|Skapa användarroll|
|RoleDelete|Radera användarroll|
|RoleList|Lista användarroller|
|RoleUpdate|Uppdatera användarroll|
|UserCreate|Skapa användare|
|UserDelete|Radera användare|
|UserList|Lista användare|
|UserUpdate|Uppdatera användare|
|UserRoleCreate|Koppla användare till roll|
|UserRoleDelete|Radera koppling emellan användare och roll|
|UerRoleList|Lista användares kopplingar till roller|

# Scalar functions

|Namn|Syfte|
|----|----|
|GetBookingEndTime|Hämta ett bokningstillfälles sluttid genom att hämta underliggande lokalboknings sluttid|
|GetBookingPrice|Räkna ut totalt bokningspris i "calculated columns"|
|GetBookingStartTime|Hämta ett bokningstillfälles starttid genom att hämta underliggande lokalboknings starttid|
|GetLocationBookingPrice|Räkna ut lokalbokningspris i "calculated columns"|
|GetResourceBookingPrice|Räkna ut resursbokningspris i "calculated columns"|
|IsBookingEmpty|Ta reda på om bokningstillfälle har några måltidsbokningar, resursbokningar eller lokalbokningar i sig|
|IsEnoughResources|Få reda på om det finns tillräcklig många resurser kvar vid resursbokning|
|IsLocationAlreadyBooked|Få reda på om lokalen redan är bokad vid ett visst tillfälle|
|IsPastFurnituringMaxPeople|Få reda på om antal personer är över tillåtet antal för möbleringen|
|IsPastLocationMaxPeople|Få reda på om antal personer är över tillåtet antal för lokalen|
|IsResourceAlreadyBooked|Få reda på om resursen redan är uppbokad under ett visst tillfälle|
|IsValidEmail|Validera angiven e-postadress i SPOC:ar och constraints|

# Check Constraints
|Tabell|Namn|Syfte|
|----|----|----|
|Booking|CK_Discount|Ser till att rabatt håller sig inom 0 och 1|
|Customer|CK_City|Ser till att ort är skriven med versaler|
|Customer|CK_EmailAddress|Ser till att det är en giltig e-postadress|
|Customer|CK_PostNumber|Ser till att det är en giltigt postnummer|
|Location|CK_LocationBookingPricePerHour|Ser till att bokingspriset inte är negativt|
|Location|CK_MaxPeople|Ser till att max antal personer inte är negativt|
|LocationBooking|CK_LocationBooking_MaxPeople|Ser till att max antal personer inte är negativt|
|LocationFurnituring|CK_LocationFurnituring_MaxPeople|Ser till att max antal personer inte är över lokalens max antal personer|
|LocationFurnituring|CK_LocationFurnituring_MaxPeople|Ser till att max antal personer inte är över lokalens max antal personer|
|Resource|CK_BookingPricePerHour|Ser till att bokningspris inte är negativt|
|Resource|CK_Count|Ser till att antal inte är negativt|
|Resource|CK_MinutesMarginAfterBooking|Ser till att minuters marginal efter bokning inte är negativt|
|ResourceBooking|CK_ResourceCount|Ser till att antal resurser inte är negativt|
|ResourceBooking|CK_ResourceCountIsAvailabe|Ser till att önskat bokat antal resurser finns lediga|