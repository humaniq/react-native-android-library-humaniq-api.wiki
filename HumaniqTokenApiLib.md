## Overview
HumaniqTokenApiLib module for store tokens

# Methods:

1. saveCredentials(
      String jwtToken, String accountId, Promise promise)


# Import module

`import { HumaniqTokenApiLib } from 'react-native-android-library-humaniq-api';`


# Example

`    HumaniqTokenApiLib.saveCredentials("jwtToken", "accountId")`
      `.then((response) => {`
        `concole.warn(response.status);`
      `});`
  