# VarsityTrade — Database Design

## 1. Overview

VarsityTrade uses Microsoft SQL Server as its relational database.

Entity Framework Core provides object-relational mapping and database access through the VarsityTradeDbContext.

The database supports identity management, university membership, marketplace listings, buyer/seller interactions, transactions, reviews, notifications, and administration.

## 2. Main Data Areas

| Data Area          | Purpose                                       |
| ------------------ | --------------------------------------------- |
| Identity and Users | User accounts and authentication              |
| Universities       | University records and membership association |
| Locations          | Location-related information                  |
| Seller Profiles    | Seller-specific profile information           |
| Categories         | Marketplace listing categories                |
| Conditions         | Product condition definitions                 |
| Listings           | Products published to the marketplace         |
| Listing Images     | Images associated with listings               |
| Saved Listings     | User-saved marketplace listings               |
| Conversations      | Buyer and seller conversations                |
| Messages           | Individual conversation messages              |
| Offers             | Cash and trade offer information              |
| Offer Items        | Items associated with trade offers            |
| Transactions       | Transaction records                           |
| Reviews            | Transaction-related user reviews              |
| Notifications      | User notification records                     |
| Reports            | Marketplace reporting and moderation          |
| Hero Banner Slides | Homepage banner content                       |
| System Settings    | Platform configuration                        |
| Audit Logs         | Administrative activity records               |
| Refresh Tokens     | Authentication token renewal records          |

## 3. Data Access

The Infrastructure project contains the Entity Framework Core DbContext and migrations.

The API uses this infrastructure to access SQL Server.

## 4. Database Migrations

Migrations are maintained in:

`VarsityTrade.Infrastructure/Migrations/`

The API startup process calls Entity Framework Core migration functionality to apply pending migrations.

Before creating or changing migrations:

1. Check the existing entity configuration.
2. Check the current database schema.
3. Confirm the intended relationship and constraints.
4. Generate the migration.
5. Review the generated migration.
6. Test the migration against a development database.

## 5. Data Integrity Considerations

Important areas for data integrity include:

- User-to-university associations.
- Listing-to-seller relationships.
- Listing category and condition references.
- Listing image ownership.
- Buyer and seller conversation relationships.
- Offer and transaction relationships.
- Review eligibility.
- Report and moderation records.
- Refresh-token ownership and expiry.

## 6. Security Considerations

- Do not store production credentials in source-controlled configuration files.
- Validate incoming identifiers and input.
- Enforce access rules in backend operations.
- Avoid exposing database entities directly where DTOs are appropriate.
- Protect user-specific records from unauthorized access.
- Validate uploaded files before storing them.

## 7. Further Documentation

For the application structure, see:

`docs/architecture/architecture.md`
