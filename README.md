# LegalLettersService

You are an expert C# architect. Generate a full .NET 8 Web API project using Clean Architecture and Domain-Driven Design principles.  
The project is for generating and managing car repossession letters.  

## Architecture Requirements:
- Use Clean Architecture layers:
  - **Domain Layer** → Entities, Value Objects, Aggregates, Domain Services
  - **Application Layer** → CQRS (Commands, Queries, Handlers), DTOs, Interfaces
  - **Infrastructure Layer** → MongoDB persistence (repositories, mappings)
  - **Presentation Layer** → ASP.NET Web API Controllers
- Implement dependency injection and MediatR for CQRS.

## Domain Model:
### Aggregates & Entities
- **Account** (append-only history, versioned)  
  - AccountId, AccountNumber, Status, Balance (Value Object), MissedPayments, Version, ValidFrom, ValidTo
- **Borrower** (append-only history, versioned)  
  - BorrowerId, Name, Address (Value Object), ContactInfo (Value Object), Version, ValidFrom, ValidTo
- **Vehicle** (append-only history, versioned)  
  - VehicleId, AccountId, Year, Make, Model, VIN, RepoStatus, Version, ValidFrom, ValidTo
- **LetterTemplate** (with embedded version history)  
  - LetterType, Versions[ { Version, Title, BodyTemplate, EffectiveDate } ]
- **Letter** (immutable)  
  - LetterId, LetterType, BorrowerId, AccountId, VehicleId, GeneratedDate, DeliveryMethod, Content, TemplateVersion

### Value Objects
- **Balance** → Amount, Currency
- **Address** → Street, City, State, Zip
- **ContactInfo** → Phone, Email, Pref

### Domain Service
- `LetterGenerationService`  
  - Takes an Account, Borrower, Vehicle, and LetterTemplate  
  - Produces a final immutable Letter object with merged content  

## Persistence
- MongoDB is the database
- Use collections: Accounts, Borrowers, Vehicles, LetterTemplates, Letters
- Store versioned entities (Accounts, Borrowers, Vehicles) in append-only style
- Store LetterTemplates with embedded Versions[]
- Store immutable Letters

## Indexing
- Accounts: { AccountId, ValidTo }, { AccountNumber (unique) }
- Borrowers: { BorrowerId, ValidTo }, { ContactInfo.Email (unique) }
- Vehicles: { VehicleId, ValidTo }, { VIN (unique) }
- LetterTemplates: { LetterType }
- Letters: { BorrowerId }, { AccountId }, { LetterType }, { GeneratedDate }

## Application Layer
- Implement CQRS:
  - Commands: GenerateLetterCommand, UpdateAccountCommand, UpdateBorrowerCommand, UpdateVehicleCommand
  - Queries: GetAccountQuery, GetBorrowerQuery, GetVehicleQuery, GetLetterTemplatesQuery, GetLettersQuery
- MediatR Handlers should call the domain service + repositories

## Web API Controllers
- `LettersController` → Generate letter, Get letters
- `AccountsController` → Get and update accounts
- `BorrowersController` → Get and update borrowers
- `VehiclesController` → Get and update vehicles
- `LetterTemplatesController` → Get templates

## Deliverables
- Fully working .NET 8 Web API project
- Organized in Clean Architecture folder structure
- Domain layer has only pure C# (no infrastructure concerns)
- Infrastructure layer implements MongoDB repositories
- Application layer uses MediatR
- Controllers are thin (only delegate to Application layer)


