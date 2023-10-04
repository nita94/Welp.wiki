# Database Schema

![Database Schema](https://github.com/nita94/Welp/blob/main/react-app/public/images/drawSQL-welp-export-2023-10-03.png)

Detailed description of the database schema and its tables can be found in the code documentation.

Navigate back to the [Home Page](Home.md).


### Table: Users
- `user_id` (Primary Key)
- `username`
- `email`
- `password_hash`
- `profile_picture_url`
- `created_at` (DateTime, to track when the account was created)
- `updated_at` (DateTime, to track the last update of the user's data)

### Table: Businesses
- `business_id` (Primary Key)
- `owner_user_id` (Foreign Key referencing Users, to identify the owner of the business)
- `name`
- `address`
- `description`
- `average_rating` (Calculating this dynamically from the Reviews table)
- `created_at`
- `updated_at`

### Table: Reviews
- `review_id` (Primary Key)
- `user_id` (Foreign Key referencing Users)
- `business_id` (Foreign Key referencing Businesses)
- `title`
- `text`
- `rating`
- `created_at`
- `updated_at`

### Table: BusinessPhotos
- `photo_id` (Primary Key)
- `business_id` (Foreign Key referencing Businesses)
- `photo_url`
- `caption`
- `uploaded_at` (DateTime, to track when the photo was uploaded)

### Table: Notifications
- `notification_id` (Primary Key)
- `user_id` (Foreign Key referencing Users)
- `message`
- `created_at`
- `read` (Boolean, to track whether the notification has been read or not)

### Table: BusinessCategories
- `category_id` (Primary Key)
- `category_name`
- `description` (A brief description of what each category entails)

### Table: BusinessCategoryMapping
- `mapping_id` (Primary Key)
- `business_id` (Foreign Key referencing Businesses)
- `category_id` (Foreign Key referencing BusinessCategories)
