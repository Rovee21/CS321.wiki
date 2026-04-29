### Changes Made:
* Added the application layer (book_service, filter_service)
* Added the persistence layer (SQLite via search_repository)

### When were these changes identified?
These changes were identified at the start of Deliverable 4 when the final sprint requirements were reviewed and the need for a layered architecture became clear

### How were these changes accommodated for?
I restructured the codebase by splitting files into three separate folders (commands/, services/, db/) to enforce layer separation, and refactored the command file to call down through services rather than handling business logic directly in the Discord interaction handler