HumaniqDownloadFileLib



# Methods
`1. downloadVideoFile(String uri, final Promise downloadPromise) `


# Usage

import { DeviceEventEmitter } from 'react-native';

....

DeviceEventEmitter.addListener('EVENT_PROGRESS_CHANGED', (event) => {
   // handle event
     console.warn(event.progress); // progress is int value
  });