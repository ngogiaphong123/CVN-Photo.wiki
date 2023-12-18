# CVN-Photo
## Landing page
### Term
User not logged in
### Landing Page Screen
![Group 3](https://github.com/ngogiaphong123/CVN-Photo/assets/76879620/98736f2e-b855-493e-a736-e8c4626e1e6d)
### Summary
This page is used to display information about the system.
### Item Description
- Item-1: Button to go to login page
- Item-2: Button to go to login page
### Operation Description
- Operation-1: Click on Item-1 to go to login page
- Operation-2: Click on Item-2 to go to register page
## Register page
### Term
User not logged in
### Register Page Screen
![Group 7](https://github.com/ngogiaphong123/CVN-Photo/assets/76879620/494f9715-aba5-4348-a8df-ee1300748b06)
### Summary
This page is used to register a new account.
### Item Description
- Item-1: Email of user
- Item-2: Display name of user
- Item-3: Password of user
- Item-4: Confirm password of user
- Item-5: Ghost button to go to login page
- Item-6: Submit button
### Operation Description
- Operation-1: Item-1 indicates email of user, user type their email to change
- Operation-2: Item-2 indicates display name of user, user type their display name to change
- Operation-3: Item-3 indicates password of user, user type their password to change
- Operation-4: Item-4 indicates confirm password of user, user type their confirm password to change
- Operation-5: User click on Item-5 to go to login page
- Operation-6: User click on Item-6 to submit register form and create new account

## Login page
### Term
User not logged in
### Login Page Screen
![Group 2](https://github.com/ngogiaphong123/CVN-Photo/assets/76879620/d9e1ebbf-e47e-406c-8a85-07b813c7adb5)
### Summary
User can login to the system by using email and password.
### Item Description
- Item-1: Email of user
- Item-2: Password of user
- Item-3: Ghost button to go to register page
- Item-4: Submit button
### Operation Description
- Operation-1: Item-1 indicates email of user, user type their email to change
- Operation-2: Item-2 indicates password of user, user type their password to change
- Operation-3: User click on Item-3 to go to register page
- Operation-4: User click on Item-4 to submit login form and login to the system
## Photos page
### Term
User logged in
### Photos Page Screen
![Group 4](https://github.com/ngogiaphong123/CVN-Photo/assets/76879620/aa6aa923-8b85-4b24-9f59-152babdd7995)
### Summary
This page is used to display photos of users, list of categories that user created before.
### Item Description
- Item-1: Upload photos button
- Item-2: Avatar of user
- Item-3: Month and year of photos
- Item-4: List of photos that taken at the same month and year above (Item-3)
- Item-5: Ghost button to go to profile page
- Item-6: Ghost button to go to photos page
- Item-7: Ghost button to go to categories page
- Item-8: List of categories that user created before
### Operation Description
- Operation-1: Click on Item-1 to open modal to upload photos
- Operation-2: Click on Item-2 to go to profile page
- Operation-3: Item-3 indicates month and year of photos that taken at.
- Operation-4: Item-4 indicates list of photos that taken at the same month and year above (Item-3)
- Operation-5: Click on Item-5 to go to profile page
- Operation-6: Click on Item-6 to go to photos page
- Operation-7: Click on Item-7 to go to categories page
- Operation-8: Item-8 indicates list of categories that user created before
## Profile page
### Term
User logged in
### Profile Page Screen
![Group 1](https://github.com/ngogiaphong123/CVN-Photo/assets/76879620/81461970-687b-463f-a1bc-d919fb70dd47)
### Summary
This page is used to display information of user.
### Item Description
- Item-1: Avatar of user
- Item-2: Email of user
- Item-3: Full name of user
- Item-4: Submit button

### Operation Description
- Operation-1: Click on Item-1 to open modal to change avatar
- Operation-2: Item-2 indicates email of user, user type their email to change
- Operation-3: Item-3 indicates full name of user, user type their full name to change
- Operation-4: Click on Item-4 to submit changes and save to database

# Photo detail page
### Term
User logged in
### Photo Detail Page Screen
![photo-detail drawio](https://github.com/ngogiaphong123/CVN-Photo/assets/76879620/b87edbb7-a446-4109-81b1-3ec485cb839b)
### Summary
This page is used to display photo detail.
### Item Description
- Item-1: Back button
- Item-2: Photo in high resolution
- Item-3: Delete button
- Item-4: Download button
- Item-5: Add to favorite button
- Item-6: Button next to see next photo
- Item-7: Photo description
- Item-8: Photo name
- Item-9: Photo date taken
- Item-10: Photo size

### Operation Description
- Operation-1: Click on Item-1 to go back to previous page
- Operation-2: Item-2 indicates photo in high resolution
- Operation-3: Click on Item-3 to delete photo
- Operation-4: Click on Item-4 to download photo
- Operation-5: Click on Item-5 to add photo to favorite
- Operation-6: Click on Item-6 to see next photo
- Operation-7: Item-7 indicates photo description
- Operation-8: Item-8 indicates photo name
- Operation-9: Item-9 indicates photo date taken and click on it to open modal to change date taken
- Operation-10: Item-10 indicates photo size
# Change date taken modal
### Term
User logged in and user want to change date taken of photo
### Change date taken modal Screen
![ChangeTakenDateModal drawio](https://github.com/ngogiaphong123/CVN-Photo/assets/76879620/b0b3ceb4-ded0-452c-9bfb-56f472c7fe36)
### Summary
This modal is used to change date taken of photo.
### Item Description
- Item-1: Date picker
- Item-2: Submit button
### Operation Description
- Operation-1: Click on Item-1 to choose taken date
- Operation-2: Click on Item-2 to submit changes and save to database
- Operation-3: Click outside modal to close modal
## Category page
### Term
User logged in and user is owner of category
### Category Page Screen
![CategoryPage drawio](https://github.com/ngogiaphong123/CVN-Photo/assets/76879620/c8ae8754-d406-442a-bc98-cfc4880f4e5c)
### Summary
This page is used to display photos of a specific category.
### Item Description
- Item-1: Category name
- Item-2: Category memo
- Item-3: Add photos button
- Item-4: The date that category created
- Item-5: The date that category updated
- Item-6: List of photos that belong to this category
### Operation Description
- Operation-1: Click on Item-1 and type new category name to change category name
- Operation-2: Click on Item-2 and type new category memo to change category memo
- Operation-3: Click on Item-3 to open modal to add photos
- Operation-4: Item-4 indicates the date that category created
- Operation-5: Item-5 indicates the date that category updated
- Operation-6: Item-6 indicates list of photos that belong to this category
- Operation-7: Click on one of photos (Item-6) to go to photo detail page
# Categories page
### Term
User logged in
### Categories Page Screen
![Categories](https://github.com/ngogiaphong123/CVN-Photo/assets/76879620/cfb4f99a-f319-4d6e-95b9-8a1a85087a73)
### Summary
This page is used to display categories that user created before.
### Item Description
- Item-1: Button to create new category
- Item-2: Category information (name, thumbnail, number of photos)

### Operation Description
- Operation-1: Click Item-1 to open modal to create new category
- Operation-2: Item-2 indicates category information (name, thumbnail, number of photos)

# Create category modal
### Term
User logged in and user want to create new category
### Create category modal Screen
![CreateCategoryModal](https://github.com/ngogiaphong123/CVN-Photo/assets/76879620/4bef5f6b-7f93-4e9f-a2dc-6d6223b2097e)
### Summary
This modal is used to create new category.
### Item Description
- Item-1: Category name
- Item-2: Category memo
- Item-3: List of photos that user can choose to make thumbnail
- Item-4: Submit button

### Operation Description
- Operation-1: Click on Item-1 and type new category name to change category name
- Operation-2: Click on Item-2 and type new category memo to change category memo
- Operation-3: Item-3 indicates list of photos that user can choose to make thumbnail and click on one of them to choose it as thumbnail
- Operation-4: Click Item-4 to create new category and save to database
- Operation-6: Click outside modal to close modal



