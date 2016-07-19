### Technical Features
Some features were developed for this project to function properly and reliably. These are as follows:
* Passwords are stored as a salted hash, so there is no possibility of passwords being stolen.
* SQL connections are optimized, i.e., even if the server allows few simultaneous connections it stores the SQL connections that are currently in use and provides them to other threads which fail to get access to a new connection. Therefore, it trades some amount of RAM for SQL connection optimization.