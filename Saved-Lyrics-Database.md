SmartLyrics handles saved lyrics using a simple DataTable saved as XML and separate text and image files. The DataTable (usually referenced as a database) acts as an index for all saved lyrics and contains other info such as track title, album, artist, header and cover URLs, Genius ID, etc.

All those files are stored in the app's 'files' folder inside `Android/data/{packageName}`.