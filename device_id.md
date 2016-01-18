Request:

    NONE

Response:

    On Success:

        device_id: "did_deviceID"

    On Failure:

        status: false

        error: "error code" // need to update to current scheme


Other Notes:

In the headers for requesting add (Will be mandatory in APIv1.1):

    device: "(Windows/iOS/Android)/(Application)/(Application Version)/(Device identifier)" Example: Windows/PicLoc/1.0.0/MY DEVICE ID -- NOT device_id

This helps with the process of restoring accounts based off of device_id's easier.

All headers are recorded as well as IP addresses and a timestamp automatically.