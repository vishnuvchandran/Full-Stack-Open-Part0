sequenceDiagram
    participant browser
    participant server

    browser->>server: POST https://studies.cs.helsinki.fi/exampleapp/new_note_spa
    activate server
    server-->>browser: responds with 201 status code
    deactivate server

    Note right of browser: The new data added on the server and the server responds with a success message