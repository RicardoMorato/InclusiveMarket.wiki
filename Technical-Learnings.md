Checking if a user is on mobile or desktop may require some overengineering since there is no official API to handle it. An example of a function to handle it can be seen below:

```javascript
export function isMobile(window) {
    let isMobile = false
    // /* One or more available input mechanism(s) cannot 
    //  hover (or there are no pointing input mechanisms) */
    if(window.matchMedia("(any-hover: none)").matches) {
      isMobile = true
    }
    console.log('isMobile', isMobile)
    return isMobile
}
```

This code will check if the device has any input mechanism capable of hovering (mouse, for example). If none is found, then it is a mobile device.
However, one problem found was testing it, since Jest keeps throwing errors saying that "[TypeError: window.matchMedia is not a function](https://stackoverflow.com/questions/39830580/jest-test-fails-typeerror-window-matchmedia-is-not-a-function)".
To fix this error, some extra overengineering will also be necessary. Due to this, we have decided to mark this as a learning material that will not be implemented on the application.