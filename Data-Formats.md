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
__Object__: An object containing joint data.

Each entry in the object looks like this:

```
JointId:{x:0,y:0,z:0}
```

where JointId, x, y and z are replaced with the actual data.

JointID can be:

AnkleLeft <br>
AnkleRight <br>
ElbowLeft <br>
ElbowRight <br>
FootLeft <br>
FootRight <br>
HandLeft <br>
HandRight <br>
HandTipLeft <br>
HandTipRight <br>
Head <br>
HipLeft <br>
HipRight <br>
KneeLeft <br>
KneeRight <br>
Neck <br>
ShoulderLeft <br>
ShoulderRight <br>
SpineBase <br>
SpineMid <br>
SpineShoulder <br>
ThumbLeft <br>
ThumbRight <br>
WristLeft <br>
WristRight

as roughly shown by this picture (joint ids are not accurate)

![Kinect Skeleton](https://i-msdn.sec.s-msft.com/dynimg/IC741371.png)

x and y are screen coords, just remember to scale them with ```Kinect.scaleX(x)``` and ```Kinect.scaleY(y)```.

z is the **distance in meters to the sensor plane**. This is like a wall running on either side of the kinect. Remember that.

### ```left``` and ```rightHandConfidence```

__Int__:This is the tracking state for the left and right hands. 1 is tracked, 0 is not.


### ```left``` and ```rightState```

__Int__: This is a number that represents the state of the hand. It is the index of the ```Kinect.HAND_STATES``` array.

It contains:

0: "unknown"
1: "notTracked"
2: "open"
3: "closed"
4: "lasso"

### ```trackingID```

__Int__: A unique ID that identifies the body.

# The ```onGesture``` data format.

```onGesture``` returns a single object that looks like this:

```js
{GestureType:1,TrackingID:72057594037928400}
```

### ```GestureType```

__Int__: A number that represents the gesture type as according to ```Kinect.GESTURE_TYPES```

The possible values are:

0: "joinedHands"
1: "waveRight"
2: "waveLeft"
3: "menu"
4: "swipeLeft"
5: "swipeRight"
6: "swipeUp"
7: "swipeDown"
8: "zoomIn"
9: "zoomOut" 

### ```TrackingID```

__Int__: A Unique ID that identifies the body that did the gesture.
