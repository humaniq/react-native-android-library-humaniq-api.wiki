## Overview
HumaniqProfileApiLib 

# Methods:

1.   getBalance(
      String id,
      final Promise promise)

2.  getTransactions(
      String id,
      int offset,
      int limit,
      final Promise promise)

3. createTransaction(String fromUserId, String toUserId,
      String toAddress,
      float amount, final Promise promise)

4. updateUserPerson(
      String accountId,
      String firstName,
      String lastName,
      final Promise promise)

5. uploadProfileAvatar(
      String accountId,
      String avatarBse64,
      final Promise promise)

6.  changeProfilePassword(
      String accountId,
      String oldPassword, String newPassword,
      final Promise promise)

7. getAccountProfile(String accountId, final Promise promise)

8. getAccountProfiles(List<String> accountIds, final Promise promise) {

9. deauthenticateUser(String accountId, final Promise promise)

# Import module

`import { HumaniqProfileApiLib } from 'react-native-android-library-humaniq-api';`


# Example

   ` HumaniqProfileApiLib.deauthenticateUser("accountId")`
    `.then((response) => {`
      `console.warn(response);`
    `})`

 ` HumaniqProfileApiLib.getAccountProfile("accountId")`
      `.then((response) => {`
        `this.props.setProfile(response);`
      `})`
      `.catch((err) => {`
      `});`
  