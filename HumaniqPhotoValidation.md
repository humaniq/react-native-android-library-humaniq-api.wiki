HumaniqPhotoValidation

To validate photos you need do next steps
call

1. `isRegistered(String base64, final Promise promise)`

and you will get facial_image_id from response
put this facial_image_id to

2. `createValidation(String facialImageId, final Promise promise)`

here you will get for e.g

`   "facial_image_validation_id": "1569730940819735619",`
        `"required_emotions": [`
            `"sad",`
            `"happy",`
            `"surprise",`
            `"fear",`
            `"angry",`
            `"disgust"`
        `]`

then you need to get facialImageValidationId from the second step AND photo(base64) responding requirements above

3. `validate(String facialImageValidationId, String base64, final Promise promise)`

Successful response(if you get this, you need to upload your photo)

`{`
    `"code": 3008,`
    `"message": "Facial Image Validation Successful"`
`}`



Fail response(if you get this, you need to try another photo)

`{`
    `"code": 3007,`
    `"message": "Facial Recognition Emotion Validation Fail"`
`}`


# Import module

`import { HumaniqPhotoValidation } from 'react-native-android-library-humaniq-api';`


# Example

   ` HumaniqPhotoValidation.isRegistered("base64Photo")`
    `.then((response) => {`
      `console.warn(response);`
    `})`

