## What was reused?
* discord.py library — used for all bot UI interactions. Documentation: https://discordpy.readthedocs.io
* Open Library API — used for book metadata lookup. Documentation: https://openlibrary.org/developers/api
* sqlite3 standard library — used for database access. Python docs: https://docs.python.org/3/library/sqlite3.html

## Why was it beneficial?
Using discord.py eliminated the need to implement raw HTTP calls to the Discord API, saving significant development time and reducing the risk of bugs. The Open Library API provided free, reliable book metadata without requiring a database of our own. Using Python's built-in sqlite3 module avoided the need to install or configure a separate database server, making the project easy to run locally with zero setup cost. Overall, reuse allowed the project to focus development effort on the core business logic rather than infrastructure.