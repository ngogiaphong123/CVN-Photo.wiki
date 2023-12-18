# Database specification
I choose MySQL as our database management system. The database is hosted on local host. The database is designed with 4 tables: users, photos, categories, and photoCategory. The ER diagram is shown below.
![webphoto](https://github.com/ngogiaphong123/CVN-Photo/assets/76879620/60ce5ff3-b54c-4e00-aacc-7bcc5ebfdb6d)
## Users
DDL command for `users` table:
```sql
CREATE TABLE `users` (
  `id` varchar(191) COLLATE utf8mb4_unicode_ci NOT NULL,
  `email` varchar(191) COLLATE utf8mb4_unicode_ci NOT NULL,
  `displayName` varchar(191) COLLATE utf8mb4_unicode_ci DEFAULT NULL,
  `password` text COLLATE utf8mb4_unicode_ci NOT NULL,
  `avatar` text COLLATE utf8mb4_unicode_ci,
  `avatarPublicId` text COLLATE utf8mb4_unicode_ci,
  `accessToken` text COLLATE utf8mb4_unicode_ci,
  `refreshToken` text COLLATE utf8mb4_unicode_ci,
  `createdAt` datetime(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3),
  `updatedAt` datetime(3) NOT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `users_email_key` (`email`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```
Columns description:
| Column         | Type         | Key         | Description                   |
| -------------- | ------------ | ----------- | ----------------------------- |
| id             | varchar(191) | Primary Key | Unique identifier of the user |
| email          | varchar(191) | Unique      | Email of the user             |
| displayName    | varchar(191) |             | Display name of the user      |
| password       | text         |             | Password of the user          |
| avatar         | text         |             | Avatar of the user            |
| avatarPublicId | text         |             | Public ID of the avatar       |
| accessToken    | text         |             | Access token of the user      |
| refreshToken   | text         |             | Refresh token of the user     |
| createdAt      | datetime(3)  |             | Created time of the user      |
| updatedAt      | datetime(3)  |             | Updated time of the user      |

## Photos
DDL command for `photos` table:
```sql
CREATE TABLE `photos` (
  `id` varchar(191) COLLATE utf8mb4_unicode_ci NOT NULL,
  `name` varchar(100) COLLATE utf8mb4_unicode_ci NOT NULL,
  `description` text COLLATE utf8mb4_unicode_ci NOT NULL,
  `url` text COLLATE utf8mb4_unicode_ci NOT NULL,
  `publicId` text COLLATE utf8mb4_unicode_ci NOT NULL,
  `size` varchar(100) COLLATE utf8mb4_unicode_ci NOT NULL,
  `userId` varchar(191) COLLATE utf8mb4_unicode_ci NOT NULL,
  `takenAt` datetime(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3),
  `createdAt` datetime(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3),
  `updatedAt` datetime(3) NOT NULL,
  `isFavorite` tinyint(1) NOT NULL DEFAULT '0',
  PRIMARY KEY (`id`),
  KEY `photos_userId_fkey` (`userId`),
  CONSTRAINT `photos_userId_fkey` FOREIGN KEY (`userId`) REFERENCES `users` (`id`) ON DELETE CASCADE ON UPDATE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```
Columns description:
| Column      | Type         | Key         | Description                                      |
| ----------- | ------------ | ----------- | ------------------------------------------------ |
| id          | varchar(191) | Primary Key | Unique identifier of the photo                   |
| name        | varchar(100) |             | Name of the photo                                |
| description | text         |             | Description of the photo                         |
| url         | text         |             | URL of the photo                                 |
| publicId    | text         |             | Public ID of the photo                           |
| size        | varchar(100) |             | Size of the photo                                |
| userId      | varchar(191) | Foreign Key | Unique identifier of the user who owns the photo |
| takenAt     | datetime(3)  |             | Taken time of the photo                          |
| createdAt   | datetime(3)  |             | Created time of the photo                        |
| updatedAt   | datetime(3)  |             | Updated time of the photo                        |
| isFavorite  | tinyint(1)   |             | Whether the photo is favorite or not             |

## Categories
DDL command for `categories` table:
```sql
CREATE TABLE `categories` (
  `id` varchar(191) COLLATE utf8mb4_unicode_ci NOT NULL,
  `name` varchar(100) COLLATE utf8mb4_unicode_ci NOT NULL,
  `memo` text COLLATE utf8mb4_unicode_ci NOT NULL,
  `url` text COLLATE utf8mb4_unicode_ci NOT NULL,
  `publicId` text COLLATE utf8mb4_unicode_ci NOT NULL,
  `userId` varchar(191) COLLATE utf8mb4_unicode_ci NOT NULL,
  `createdAt` datetime(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3),
  `updatedAt` datetime(3) NOT NULL,
  PRIMARY KEY (`id`),
  KEY `categories_userId_fkey` (`userId`),
  CONSTRAINT `categories_userId_fkey` FOREIGN KEY (`userId`) REFERENCES `users` (`id`) ON DELETE CASCADE ON UPDATE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```
Columns description:
| Column    | Type         | Key         | Description                                         |
| --------- | ------------ | ----------- | --------------------------------------------------- |
| id        | varchar(191) | Primary Key | Unique identifier of the category                   |
| name      | varchar(100) |             | Name of the category                                |
| memo      | text         |             | Memo of the category                                |
| url       | text         |             | URL of the category                                 |
| publicId  | text         |             | Public ID of the category                           |
| userId    | varchar(191) | Foreign Key | Unique identifier of the user who owns the category |
| createdAt | datetime(3)  |             | Created time of the category                        |
| updatedAt | datetime(3)  |             | Updated time of the category                        |

## PhotoCategory
DDL command for `photoCategory` table:
```sql
CREATE TABLE `photoCategory` (
  `photoId` varchar(191) COLLATE utf8mb4_unicode_ci NOT NULL,
  `categoryId` varchar(191) COLLATE utf8mb4_unicode_ci NOT NULL,
  PRIMARY KEY (`photoId`,`categoryId`),
  KEY `photoCategory_categoryId_fkey` (`categoryId`),
  CONSTRAINT `photoCategory_categoryId_fkey` FOREIGN KEY (`categoryId`) REFERENCES `categories` (`id`) ON DELETE CASCADE ON UPDATE CASCADE,
  CONSTRAINT `photoCategory_photoId_fkey` FOREIGN KEY (`photoId`) REFERENCES `photos` (`id`) ON DELETE CASCADE ON UPDATE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```
Columns description:
| Column     | Type         | Key                      | Description                       |
| ---------- | ------------ | ------------------------ | --------------------------------- |
| photoId    | varchar(191) | Primary Key, Foreign Key | Unique identifier of the photo    |
| categoryId | varchar(191) | Primary Key, Foreign Key | Unique identifier of the category |

