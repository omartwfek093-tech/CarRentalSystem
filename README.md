🚗 Car Rental SystemA clean, Object-Oriented C# Console Application for managing vehicle fleets, customer rentals, contracts, and automated invoicing.📖 OverviewThe Car Rental System is a menu-driven C# console application designed to simulate real-world vehicle rental operations. Built around core Object-Oriented Programming (OOP) principles, it manages a diverse fleet of vehicles (Cars, Motorcycles, and Vans), tracks customer profiles and VIP memberships, enforces contract validation rules, and generates itemized invoices with dynamic discounts and late-return penalties.✨ Key Features🚘 Multi-Vehicle Fleet Management: Supports Cars, Motorcycles, and Vans, each with specialized attributes (seats & AC, engine CC & helmet, cargo capacity) and custom pricing rules.👤 Customer & VIP System: Tracks customer contact info, embedded addresses, rental history counts, and automatic 10% VIP discounts.📝 Smart Rental Contracts: Prevents double-booking unavailable vehicles, validates rental durations, automatically updates vehicle availability, and tracks late return days.🧾 Automated Invoicing: Calculates base rent, VIP discounts, late fees ($1.5\times$ daily rate per late day), and prints a clean breakdown with the chosen payment method (Cash / Visa).🛡️ Defensive Validation: Built-in property guards and exception handling (ArgumentNullException, ArgumentException, InvalidOperationException) to keep data consistent.💻 Interactive Console UI: Straightforward, loop-based CLI menu for browsing available vehicles, creating contracts, and processing returns.🧠 OOP Concepts ImplementedConceptImplementation in ProjectAbstractionVehicle is defined as an abstract base class with an abstract CalculateRent(int days) method.InheritanceCar, Motorcycle, and Van inherit shared properties and behaviors from Vehicle.Polymorphism (Overriding)Each subclass overrides CalculateRent(int days) and DisplayInfo() with type-specific fees and details.Polymorphism (Overloading)Vehicle overloads CalculateRent(int days) and CalculateRent(int days, double extraFees).EncapsulationPrivate backing fields with setter validation (e.g., fallback defaults for invalid prices, seats, engine CC, cargo capacity, or empty strings) and private set properties to protect state.Composition & AggregationCustomer composes an Address; Showroom aggregates collections of Vehicle, Customer, RentalContract, and Invoice.🏗️ System Architecture (UML Class Diagram)classDiagram
    class Address {
        -string _Street
        -string _City
        +string Street
        +string City
        +GetFullAddress() string
    }

    class Customer {
        -string _Phone
        -string _LicenseNumber
        +string Name
        +Address Address
        +bool IsVIP
        +int RentalsCount
        +GetDiscountRate() double
        +IncrementRentals() void
        +DisplayInfo() void
    }

    class Vehicle {
        <<abstract>>
        -double _dailyPrice
        +string PlateNumber
        +string Model
        +string Color
        +bool IsAvailable
        +double DailyPrice
        +MarkAsRented() void
        +MarkAsAvailable() void
        +CalculateRent(int days)* double
        +CalculateRent(int days, double extraFees) double
        +DisplayInfo() void
    }

    class Car {
        -int _seatsCount
        +int SeatsCount
        +bool HasAC
        +CalculateRent(int days) double
        +DisplayInfo() void
    }

    class Motorcycle {
        -int _engineCC
        +int EngineCC
        +bool HasHelmet
        +CalculateRent(int days) double
        +DisplayInfo() void
    }

    class Van {
        -double _cargoCapacity
        +double CargoCapacity
        +CalculateRent(int days) double
        +DisplayInfo() void
    }

    class RentalContract {
        +int ContractId
        +Customer Customer
        +Vehicle Vehicle
        +int PlannedDays
        +int ActualDays
        +bool IsClosed
        +CloseContract(int actualDays) void
        +GetLateDays() int
        +DisplayContract() void
    }

    class Invoice {
        +int InvoiceId
        +RentalContract Contract
        +string PaymentMethod
        +double BaseAmount
        +double DiscountAmount
        +double LateFee
        +double FinalTotal
        +PrintInvoice() void
    }

    class Showroom {
        +List~Vehicle~ Vehicles
        +List~Customer~ Customers
        +List~RentalContract~ Contracts
        +List~Invoice~ Invoices
        +AddVehicle(Vehicle) void
        +AddCustomer(Customer) void
        +ShowAvailableVehicles() void
        +StartRental(...) RentalContract
        +EndRental(...) Invoice
    }

    Customer *-- Address
    Vehicle <|-- Car
    Vehicle <|-- Motorcycle
    Vehicle <|-- Van
    RentalContract --> Customer
    RentalContract --> Vehicle
    Invoice --> RentalContract
    Showroom o-- Vehicle
    Showroom o-- Customer
    Showroom o-- RentalContract
    Showroom o-- Invoice
💰 Pricing & Billing RulesAll prices are calculated in Egyptian Pounds (EGP).1. Base Rental CalculationEach vehicle type adds a flat service/preparation fee to the daily rate:Car: $\text{BaseAmount} = (\text{DailyPrice} \times \text{PlannedDays}) + 100$Motorcycle: $\text{BaseAmount} = (\text{DailyPrice} \times \text{PlannedDays}) + 50$Van: $\text{BaseAmount} = (\text{DailyPrice} \times \text{PlannedDays}) + 300$2. Discounts & Late FeesVIP Discount: VIP customers receive a $10\%$ discount on the base amount:
$$\text{DiscountAmount} = \text{BaseAmount} \times 0.10$$Late Return Penalty: If $\text{ActualDays} > \text{PlannedDays}$, each late day is charged at $1.5\times$ the vehicle's daily price:
$$\text{LateFee} = (\text{ActualDays} - \text{PlannedDays}) \times (\text{DailyPrice} \times 1.5)$$3. Final Invoice Total$$\text{FinalTotal} = \text{BaseAmount} - \text{DiscountAmount} + \text{LateFee}$$🚘 Pre-Loaded Showroom FleetThe application initializes with 8 ready-to-rent vehicles:TypePlate NumberModelColorDaily Price (EGP)SpecsCarABC-123Toyota CorollaWhite8005 Seats, ACCarKIA-201Kia CeratoBlack7505 Seats, ACCarHYU-305Hyundai ElantraSilver8505 Seats, ACCarBMW-520BMW 520iBlue2,0005 Seats, ACMotorcycleMOT-456Yamaha R3Black300321 CC, Helmet IncludedMotorcycleHON-600Honda CBRRed450600 CC, Helmet IncludedVanVAN-789Mercedes SprinterSilver1,2001,500 Kg CargoVanTOY-900Toyota HiAceWhite1,0001,200 Kg Cargo🚀 Getting StartedPrerequisites.NET SDK (.NET 6.0 or later recommended)Any C# IDE (Visual Studio, JetBrains Rider, or VS Code with C# Dev Kit)Installation & RunningClone the repository:git clone https://github.com/your-username/CarRentalSystem.git
cd CarRentalSystem
Build and run the project:dotnet run
💻 Usage Example========= Car Rental System =========
1. Show Available Vehicles
2. Rent a Vehicle
3. Return Vehicle & Print Invoice
4. Exit
Choose an option: 2

--- Enter Your Details ---
Name: Ahmed Hassan
Street: Tahrir St
City: Cairo
Phone: 01012345678
License Number: EGY-98765
Are you a VIP customer? (y/n): y

Enter Vehicle Plate Number (e.g., KIA-201): KIA-201
Planned Rental Days: 3

Rental Successful!
----- Rental Contract Details -----
Contract ID: 1
Customer: Ahmed Hassan
Vehicle: Kia Cerato
Planned Days: 3
Actual Days: Not returned yet
Status: Open
Late Days: 0
-----------------------------------
When returning the vehicle (Option 3), enter the Contract ID, Actual Days Used, and Payment Method to close the contract, free up the vehicle, and print the final invoice.👥 Team ContributionsThis project was collaboratively developed and organized into modular #region blocks:MemberModule / ClassesResponsibilitiesPerson 1 ([Name])Address, CustomerCustomer profile management, address composition, VIP discount logicPerson 2 ([Name])Vehicle, CarAbstract Vehicle hierarchy, rent overloading, Car specializationPerson 3 ([Name])Motorcycle, VanMotorcycle and Van subclasses, custom validation & rent formulasPerson 4 ([Name])RentalContractContract lifecycle, defensive validation, late-day calculationPerson 5 ([Name])InvoiceAutomated billing, discount & late-fee aggregation, invoice printingPerson 6 ([Name])ShowroomFleet/customer/contract orchestration and rental workflow management🔮 Future Enhancements[ ] Persist data using JSON / SQL Server instead of in-memory lists.[ ] Add try-catch input handling in Program.cs to prevent crashes on non-numeric console input.[ ] Support case-insensitive plate number search and returning customer lookup.[ ] Add unit tests (xUnit / NUnit) for pricing, discounts, and contract exceptions.
