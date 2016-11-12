This page describes the format of the two events, ```onFrame``` and ```onGesture```.

## The ```onFrame``` data format:

```onFrame``` returns an array of objects. These object represent the users that the Kinect sees. Each User looks something like this:

```js
{
    isTracked:true,
    joints:{
        //See joint section
    },
    leftHandConfidence:1,
    leftHandState:1,
    rightHandConfidence:1,
    rightHandState: 1,
    trackingID: 72057594037928400
}
```

### ```isTracked```

__Boolean:__ Self explanatory. Represents whether the user is being tracked.

### ```joints```
__Object__: 