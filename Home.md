Welcome to the IceFire wiki!

This React will display books, authors and characters from the Ice And Fire series. One can also read and add comments. This project was for a Backend Engineer Technical Assessment project.

This wiki shall contain the UI designs for the app.

[Figma UI design](https://www.figma.com/file/gBwLRU6L04yW8YnF7YbfNP/IceFire?node-id=1%3A2)

## Components Design

App Component

   - BookList component (list of books)

      - Book component (contains title, author & commentsCount)

         - CharactersList component (displayed when title is clicked)

              - Character (contains name, age, gender)

         - CommentsList component (displayed when commentsCount is clicked)

              -> AddComment (contains input field and button) & Comment (ipAddress, date, commentText)