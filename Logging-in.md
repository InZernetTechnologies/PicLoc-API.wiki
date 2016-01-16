### Logging in(/login)

`username: "yourUsername" // Username to the account`

`password: "yourPassword" //'yourPassword' can either be the password or a valid token`

`device_id: "aaaaabbbbbcccccdddddeeeeeeffffff" // 32 bit device identifier to lock the account to the device`


### Response

    Array(
    [status] => true
    [snaps] => Array
        (
            [0] => Array
                (
                    [id] => 1
                    [id_from] => 1
                    [id_to] => 1
                    [time] => 10
                    [sent] => 1051050315
                    [type] => image
                )

            [1] => Array
                (
                    [id] => 2
                    [id_from] => 2
                    [id_to] => 1
                    [time] => 3
                    [sent] => 1051050315
                    [type] => image
                )

            [2] => Array
                (
                    [id] => 3
                    [id_from] => 4
                    [id_to] => 1
                    [time] => 3
                    [sent] => 1051050315
                    [type] => image
                )

            [3] => Array
                (
                    [id] => 4
                    [id_from] => 1
                    [id_to] => 1
                    [time] => 10
                    [sent] => 1051050315
                    [type] => image
                )

        )

    )



### Error Codes

`pNU: No username in request`

`pNP: No password in request`

`pNDID: No device_id in request`

`pDBF: Database failure`

`pGTF: Generating token failed (Usually caused by conflicting token from previous session, retying should fix it)`

`pIE1: Internal Error while logging in`

`pAL: Account locked to different device than the one you are trying to login onto`

`pILI: Incorrect login information (Incorrect username, password or token will throw this)`

### Error code response

    Array
    (
        [status] => false
        [code] => pILI
        [message] => Incorrect Login Information
    )


### Breaking down response

`status: true/false (if the an error was present, false is thrown, if everything went ok, true)`

`code: error code if status is false, starts with 'p' or 'p_'`

`message: a human readable message of the error`

`snaps: if no error was thrown, another array of snaps are generated`

    id: the id of the snap which is then used to get the snap

    id_from: the id of the user who sent the snap

    id_to: id to the user (whoever is logging in)

    time: how long the snap will last

    sent: UNIX timestamp when the snap was sent

    type: image/media