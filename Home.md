# Table of Contents

1. [Yelp Clone Project Features and User Stories](#yelp-clone-project-features-and-user-stories)
   - [Core Features](#core-features)
   - [User Stories](#user-stories)
     - [User Reviews](#user-reviews)
     - [Business Listings](#business-listings)
2. [Database Schema](#database-schema)
3. [Wireframe Images](#wireframe-images)
   - [Add a Business](https://github.com/nita94/Welp/blob/main/yelp_add_a_business.png)
   - [Add a Review](https://github.com/nita94/Welp/blob/main/yelp_add_a_review.png)
   - [Home Page with Navbar](https://github.com/nita94/Welp/blob/main/yelp_home_navbar.png)
   - [Home Page (Unsigned In)](https://github.com/nita94/Welp/blob/main/yelp_home_unsignedin.png)
   - [User Profile](https://github.com/nita94/Welp/blob/main/yelp_user_profile.png)

# Yelp Clone Project Features and User Stories

## Core Features

1. **User Reviews**
   - **Description:** Allow users to write and read reviews for restaurants or businesses.
   - **CRUD Operations:**
     - **Create (C):** Users can submit a review, including a title, text, and a rating (e.g., 1 to 5 stars).
     - **Read (R):** Display a list of reviews for each restaurant/business, including the review text, the user's name, and their rating.
   - **External API/NPM Packages:** N/A

2. **Business Listings**
   - **Description:** Enable users to view a list of restaurants or businesses, including details like name, address, and average rating.
   - **CRUD Operations:**
     - **Read (R):** Display a list of businesses, including their name, address, and average rating based on user reviews.
     - **Update (U):** Allow administrators to edit business details such as the name or address.
     - **Destroy (D):** Allow administrators to remove a business from the listings.
   - **External API/NPM Packages:** N/A

## User Stories

### User Reviews

**As a user, I want to be able to:**

1. **Create a Review (C):**
   - Visit the "Write a Review" page.
   - Fill out the review form with a title, text, and rating.
   - Submit the review for a specific business.

2. **Read Reviews (R):**
   - View a list of reviews for a business on its page.
   - Click on a review to view its full text and rating.

### Business Listings

**As a user, I want to be able to:**

1. **View Business Listings (R):**
   - Visit the homepage to see a list of businesses.
   - Click on a business to view its details, including name, address, and average rating.

**As an administrator, I want to be able to:**

1. **Update Business Details (U):**
   - Access an admin panel.
   - Edit the name, address, or other details of a business.

2. **Remove a Business (D):**
   - Access an admin panel.
   - Delete a business listing.

## Database Schema

![Database Schema](https://github.com/nita94/Welp/blob/main/drawSQL-welp-export-2023-10-03.png)


## Wireframe Images

![Add a Business](https://github.com/nita94/Welp/blob/main/yelp_add_a_business.png)
![Add a Review](https://github.com/nita94/Welp/blob/main/yelp_add_a_review.png)
![Home Page with Navbar](https://github.com/nita94/Welp/blob/main/yelp_home_navbar.png)
![Home Page (Unsigned In)](https://github.com/nita94/Welp/blob/main/yelp_home_unsignedin.png)
![User Profile](https://github.com/nita94/Welp/blob/main/yelp_user_profile.png)
