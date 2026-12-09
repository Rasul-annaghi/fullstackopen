```mermaid
sequenceDiagram
    participant browser
    participant server

    Note right of browser: The browser prevents default form submit, adds the new note to the local list, and redraws the notes on the page

    browser->>server: POST https://studies.cs.helsinki.fi/exampleapp/new_note_spa
    activate server
    Note left of server: The server parses the JSON payload and adds the new note to the notes array
    server-->>browser: HTTP status code 201 Created
    deactivate server
```