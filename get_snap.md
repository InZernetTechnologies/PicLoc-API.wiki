To get a snap you must supply (4) things in POST:

    username: "myUsername"
    password: "myPassword" // Starting APIv1.1, get_snap will require you to use the token you received on logging in
    device_id: "did_myDID"
    snap_id: "1" // The snap ID

Successful response:

    **The header 'Content-Type' will be image/png**

The image will be downloadable / viewable once then marked read

Non-successful response:

    **The header 'Content-Type' will be application/json**

Error Codes:

    pNU: No username in POST
    pNP: No password in POST
    pNSID: No snap_id in POST
    pNDID: No device_id in POST
    pSNR: Snap not readable or does not exist on the server
**other error codes could be provided on this page as it uses account.class and snap.class**