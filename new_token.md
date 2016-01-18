Request:

    username: "myUsername"

    password: "myPassword"

    device_id: "did_myDID"


Response:

    On success:

        token: "new token"

    On Failure:

        status: false

        code: "errorCode, begins with p"

        message: "error message, useful to give users if sent"


Error Codes:

    pNU, pNP, pDID, all documented before

    pGTF: Token generation failure. Token conflict (trying again usually fixes it)

    If a pGTF happens, the whole page will break and not respond with JSON.