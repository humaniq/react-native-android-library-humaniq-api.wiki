## Overview
HumaniqContactsApiLib module works with contacts

**You need to request permissions (runtime) to READ_CONTACTS**

# Methods:

1. extractAllPhoneNumbers(final Promise promise) - return all contacts which registered in the humaniq system

# Import module

`import { HumaniqContactsApiLib } from 'react-native-android-library-humaniq-api';`


# Example

`  HumaniqContactsApiLib.extractAllPhoneNumbers()`
      `.then((response) => {`
      `})`
      `.catch((err) => {`
      `});`
  