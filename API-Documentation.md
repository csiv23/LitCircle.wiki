| Endpoint                                | Method | Description                                                       | Input                                  | Output                         |
|-----------------------------------------|--------|-------------------------------------------------------------------|----------------------------------------|--------------------------------|
| `/api/users/register`                   | POST   | Register a new user                                               | Name, Password, Email, Role            | userID                         |
| `/api/users/login`                      | POST   | User login                                                        | Email, Password                        | userID                         |
| `/api/users/{userId}`                   | PATCH  | Update user profile                                               | userID, {name, email}                  | -                              |
| `/api/users/{userId}/wishlist`          | POST   | Add book to user's wishlist                                       | userID, bookID                         | -                              |
| `/api/users/{userId}/booksRead`         | POST   | Mark book as read                                                 | userID, bookID                         | -                              |
| `/api/users/{userId}/follow`            | PATCH  | Follow another user                                               | userID1 (follower), userID2 (followed) | -                              |
| `/api/users/{userId}/followers`         | GET    | Get a user's followers                                            | userID                                 | list of userID                 |
| `/api/users/{userId}/clubs`             | GET    | Get clubs a user is in                                            | userID                                 | list of clubID                 |
| `/api/users/{userId}/wishlist`          | GET    | Get a user's wishlist                                             | userID                                 | list of bookID                 |
| `/api/users/{userId}/booksRead`         | GET    | Get books a user has read                                         | userID                                 | list of bookID                 |
| `/api/books/search`                     | GET    | Search books via Google Books API                                 | {title?, author?}                      | list of bookID                 |
| `/api/books/{bookId}`                   | GET    | Get book details (supplemented with Google Books API if necessary) | bookID                                 | Book {title, author, #reads, clubs reading} |
| `/api/clubs`                            | POST   | Create a new bookclub                                             | -                                      | clubID                         |
| `/api/clubs/{clubId}`                   | PATCH  | Update club information                                           | clubID                                 | -                              |
| `/api/clubs/{clubId}/join`              | POST   | Join a bookclub                                                   | userID, clubID                         | -                              |
| `/api/clubs/{clubId}/leave`             | POST   | Leave a bookclub                                                  | userID, clubID                         | -                              |
| `/api/clubs/{clubId}/members`           | GET    | Get members of a club                                             | clubID                                 | list of user ID                |
| `/api/clubs/{clubId}/meetings`          | POST   | Schedule a new meeting                                            | clubID, {date, location}               | -                              |
| `/api/clubs/{clubId}/wishlist`          | GET    | Get a club's wishlist                                             | clubID                                 | list of bookID                 |
| `/api/clubs/{clubId}/currentBook`       | GET    | Get a club's current book                                         | clubID                                 | bookID                         |
| `/api/clubs/{clubId}/booksRead`         | GET    | Get books a club has read                                         | clubID                                 | list of bookID                 |
| `/api/clubs/{clubId}/recommendBook`     | POST   | Recommend a book for the club                                     | bookID, clubID                         | -                              |
| `/api/clubs/{clubId}/markCurrentBookAsRead` | POST   | Mark the current book as read                                    | clubID                                 | -                              |
| `/api/clubs/{clubId}/addBookToWishlist` | POST   | Add a book to the club's wishlist                                 | clubID, bookID                         | -                              |
| `/api/clubs/{clubId}/delete`            | DELETE | Delete a bookclub                                                 | clubID                                 | -                              |
| `/api/home/clubs`                       | GET    | Get a sorted list of clubs for the homepage                       | -                                      | list of (club name, #followers) |
| `/api/home/books`                       | GET    | Get a sorted list of books for the homepage                       | -                                      | list of (book name, #reads)    |
| `/api/users/{userId}/meetings`          | GET    | Get a list of upcoming meetings for the user                      | userID                                 | list of (club name, date, location) |
