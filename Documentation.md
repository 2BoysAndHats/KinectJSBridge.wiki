# The Kinect Object

### Constructor:
```js
new Kinect()
```
Creates a new Kinect object, **but does not connect to the server**.

### Instance Methods:

#### ```.connect([url])```

Connects to the server.

The optional paramater ```url``` is useful if you want to connect to a different url (default is ```ws://localhost:8070/kinect```)

### Instance Events:

(Override these functions)

#### ```onFrame```

Usage:

```js
var kinectInstance = new Kinect()
kinectInstance.connect()

kinectInstance.onFrame = function (frameData) {
    //Do whatever you want with frameData!!
}
```
Is fired when a body frame comes in. See [section on data formats](https://github.com/2BoysAndHats/KinectJSBridge/wiki/Data-Formats) for more.

#### ```onGesture```

Usage:

```js
var kinectInstance = new Kinect()
kinectInstance.connect()

kinectInstance.onGesture = function (gestureData) {
    //Do whatever you want with gestureData!!
}
```
Is fired when a user does a gesture. Currently only works with the closest user. See [section on data formats](https://github.com/2BoysAndHats/KinectJSBridge/wiki/Data-Formats) for more.

### Static methods:
#### ```Kinect.scaleX(x [,width])```

This function takes a joint x, and scales it to within the screen's size. Use with every joint, otherwise expect weird results.

The optional parameter width is the screen width by default, change if you want smaller view range.

#### ```Kinect.scaleY(y [,height])```

This function takes a joint y, and scales it to within the screen's size. Use with every joint, otherwise expect weird results.

The optional parameter height is the screen height by default, change if you want smaller view range.