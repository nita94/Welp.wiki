# Core Features and User Stories

## Core Features

### 1. Business Listings
   - **Description:** Users can view business listings and manage their own listings.
   - **CRUD Operations:**
     - **Create:** Business owners can add new businesses.
     - **Read:** All users can view business details.
     - **Update:** Business owners can modify their own business details.
     - **Delete:** Business owners can remove their own businesses.

### 2. User Reviews
   - **Description:** Users can create, read, and manage their reviews for businesses.
   - **CRUD Operations:**
     - **Create:** Users can add new reviews.
     - **Read:** Users can view all reviews.
     - **Update:** Users can modify their own reviews.
     - **Delete:** Users can delete their own reviews.

## User Stories

### Business Listings
**As a user, I want to be able to:**
- **View Business Listings (R):**
   - Navigate to `/businesses` to view all businesses.
   - Click on a business to view details at `/businesses/:businessId`.

**As a business owner, I want to be able to:**
- **Add a New Business (C):**
   - Navigate to `/add-business` and add a new business.
- **Update Business Details (U):**
   - Navigate to `/businesses/edit/:businessId` to edit my business details.
- **Remove a Business (D):**
   - Delete my business listing at `/businesses/delete/:businessId`.

### User Reviews
**As a user, I want to be able to:**
- **Create a Review (C):**
   - Navigate to `/businesses/:businessId/write-review` to add a review.
- **Read Reviews (R):**
   - View reviews for a business at `/businesses/:businessId`.
- **Update a Review (U):**
   - Navigate to `/reviews/edit/:reviewId` to edit my review.
- **Delete a Review (D):**
   - Delete my review at `/reviews/delete/:reviewId`.

Navigate back to the [Home Page](Home.md).
