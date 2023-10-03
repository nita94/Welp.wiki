# Core Features and User Stories

## Core Features

### 1. Business Listings
   - **Description:** Users can view and administrators can manage business listings.
   - **CRUD Operations:**
     - **Create:** Administrators can add new businesses with details.
     - **Read:** Users can view business details.
     - **Update:** Administrators can modify business details.
     - **Delete:** Administrators can remove businesses.

### 2. User Reviews
   - **Description:** Users can create, read, and manage their reviews for businesses.
   - **CRUD Operations:**
     - **Create:** Users can add new reviews for businesses.
     - **Read:** Users can view all reviews for a business.
     - **Update:** Users can modify their reviews.
     - **Delete:** Users can delete their reviews.

## User Stories

### Business Listings
**As a user, I want to be able to:**
- **View Business Listings (R):**
   - Navigate to `/businesses` to view all businesses.
   - Click on a business to view details at `/businesses/:businessId`.

**As an administrator, I want to be able to:**
- **Add a New Business (C):**
   - Navigate to `/admin-panel/:userId` and add a new business.
- **Update Business Details (U):**
   - Navigate to `/admin-panel/edit-business/:businessId` to edit business details.
- **Remove a Business (D):**
   - Delete a business listing at `/admin-panel/:userId`.

### User Reviews
**As a user, I want to be able to:**
- **Create a Review (C):**
   - Navigate to `/businesses/:businessId/write-review` to add a review.
- **Read Reviews (R):**
   - View reviews for a business at `/businesses/:businessId`.
- **Update a Review (U):**
   - Navigate to `/reviews/edit/:reviewId` to edit my review.
- **Delete a Review (D):**
   - Delete my review at `/reviews/edit/:reviewId`.

Navigate back to the [Home Page](Home.md).
