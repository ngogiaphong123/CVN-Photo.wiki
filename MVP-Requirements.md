# MVP requirements <!-- omit in toc -->
- [1. Functional Requirements](#1-functional-requirements)
  - [1.1. User Account Management](#11-user-account-management)
  - [1.2. Category Management](#12-category-management)
  - [1.3. Photo Management](#13-photo-management)
## 1. Functional Requirements
### 1.1. User Account Management
Users can register with a valid email address, display name, password, and optional avatar.
Users can log in and log out of their accounts.
Users can view and edit their profiles.
Each user account is identified by a unique email (account ID).
Display name is user-configurable.
Passwords are securely stored and hashed.
Users can upload and change their avatar.
### 1.2. Category Management
Users can add a new category with a unique name (max-length: 100) and an optional memo.
Users can view details of a category, including its name and memo.
Users can edit the name and memo of a category.
Users can delete a category.
### 1.3. Photo Management
Users can add a new photo with a name (max-length: 100) and assign it to an existing category.
Users can update the name and category of a photo.
Users can delete a photo.
Users can view a list of all photos.
Users can view detailed information about a photo, including the photo, name, author, file size, file type, and last updated timestamp.
