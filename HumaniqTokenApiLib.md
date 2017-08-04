## Overview
HumaniqTokenApiLib module for store tokens

# Methods:

1. saveCredentials(ReadableMap credentials, Promise promise)
# Input params

`facial_image_id`

`password`

`device_imei`

`account_id`

`token`

# Import module

`import { HumaniqTokenApiLib } from 'react-native-android-library-humaniq-api';`


# Example

`    HumaniqTokenApiLib.saveCredentials("jwtToken", "accountId")`
      `.then((response) => {`
        `concole.warn(response.status);`
      `});`
  