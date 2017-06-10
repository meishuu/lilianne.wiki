## Features

### Major
* Allow web client to sort their local queue
* Allow web client to submit multiple songs while they are still processing
* Display global song queue
* Detect and skip silence at start and end of a song
* Add voteskipping
  - DJ's vote is an instant skip
  - Number of votes required should be determined by an algorithm
    - Generally require majority (stricly >50%)
    - Penalize long songs (allow <50% if, e.g., 10+ minutes long)
* Post now playing, global queue, and web client URL in music text channel
* Add YouTube playlist uploading
  - Add OAuth integration for private playlists
* Allow connecting to multiple Discord servers

### Minor
* Allow setting baseline volume adjustment in config
* Skip deafened users from having a turn in the DJ order
* Fade into/out of web page on load/error
  - See [`react-transition-group`](https://github.com/reactjs/react-transition-group)
* Allow other configuration formats
  - JS and YAML at minimum
  - Maybe argv and env overrides?
* Show user's server nickname if given
* Allow scrolling down the song history
  - See [`react-infinite`](https://github.com/seatgeek/react-infinite)
* Handle being moved to another voice channel by another person

## Miscellaneous
* Add [TSLint](https://palantir.github.io/tslint/)
* Add [bunyan](https://github.com/trentm/node-bunyan) logging
* Clear song cache periodically
* Upgrade tsconfig from `noImplicitAny` to `strict`?
* Get our own proper app icon

## Refactoring

### Server
* Move config stuff into its own file
* Split out `timeStr` and `humanize` to their own file so client code can import it
* Better `handler` interface?
* Check when to play next song based on events instead of timer

### Client
* Convert to TypeScript
  - Eliminate dependencies on ESLint and possibly Babel

## Documentation
* Better explain all possible config options
