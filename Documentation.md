# The Kinect Object

### Constructor:
```js
new Kinect()
```
Creates a new Kinect object, **but does not connect to the server**.

### Methods:

#### ```.connect([url])```

Connects to the server.

The optional paramater ```url``` is useful if you want to connect to a different url (default is ```ws://localhost:8070/kinect```)

