
# VarsityTrade — Testing Strategy

## 1. Objective

The purpose of testing is to verify that the backend, MVC frontend, database, authentication, and marketplace workflows operate correctly together.

Testing should verify complete user flows, not merely confirm that individual endpoints or classes exist.

## 2. Current Testing Position

The application has been tested during development, including backend and API work.

A dedicated automated test project is not currently present in the repository's solution.

This means automated unit and integration test coverage must still be established.

## 3. Planned Test Areas

### API Testing

- Successful and unsuccessful authentication.
- Listing retrieval.
- Listing creation and updates.
- Invalid request handling.
- Authorization failures.
- University access restrictions.
- Buyer and seller operations.
- Administrative API access.

### Database Testing

- Entity relationships.
- Required fields and constraints.
- Migration behaviour.
- Data persistence.
- Referential integrity.

### MVC Integration Testing

- API response handling.
- Login and session behaviour.
- Listing display.
- Search and filtering.
- Buyer and seller page navigation.
- Error handling when API requests fail.

## 4. End-to-End Testing

### Guest Flow

Home → Browse → Search and Filters → Listing Details → Login Requirement

### Buyer Flow

Register/Login → University Restriction → Browse → Search and Filters → Listing Details → Save Listing → Message Seller → Make Offer → Inbox → Reviews → Activity

### Seller Flow

Activate Seller → Dashboard → Create Listing → Upload Images → Edit/Delete Listing → Active Listing Count → Offers → Inbox → Reviews → Activity

### Admin Flow

Dashboard → Statistics → Users → Search and Filters → Listings → Featured Listings → Reports → Activity → Banners → Rotation → Settings → Moderation

## 5. Manual Testing Evidence

For each tested feature, record:

- Test scenario.
- Expected result.
- Actual result.
- Pass or fail.
- Relevant screenshot or response.
- Any defect identified.

## 6. Automated Testing Roadmap

A dedicated test project should be added to the solution.

Recommended areas:
- Unit tests for application services.
- API integration tests.
- Authentication and authorization tests.
- Database integration tests.
- MVC workflow tests.

The testing framework and test dependencies should be selected when the test project is introduced.

## 7. Quality Standard

A feature should only be considered verified when the complete expected flow has been tested, including failure scenarios and access restrictions.

A successful build alone does not prove that the application works correctly.
