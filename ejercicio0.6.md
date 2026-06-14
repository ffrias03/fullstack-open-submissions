sequenceDiagram
    participant browser
    participant server

    browser->>server: POST https://studies.cs.helsinki.fi/exampleapp/new_note_spa
    activate server
    Note left of server: Servidor guarda la nota y responde con JSON
    server-->>browser: 201 Created (o 200 OK) {"message":"note created"}
    deactivate server

    Note right of browser: El navegador añade la nueva nota al DOM sin recargar la página
