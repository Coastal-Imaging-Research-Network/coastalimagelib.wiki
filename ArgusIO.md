[argusIO.py](https://github.com/Coastal-Imaging-Research-Network/coastalimagelib/blob/dev/src/coastalimagelib/argusIO_v2.py) has an Argus specific class and class methods to work with *.raw Argus sensor data

DeBayering workflow:
1. Initialize cameraIO object
2. Call readRaw()
3. Call deBayer()
   - Grayscale frame now saved in self.imGray
                          OR
   Call deBayer(rgb=True) if RBG desired
   - RGB components saved in self.imR, self.imG, self.imB

# cameraIO class definition
### **`cameraIO`**
[source](https://github.com/Coastal-Imaging-Research-Network/coastalimagelib/blob/33345ad5fd8dabfb5935430aa0880ae32601007d/src/coastalimagelib/argusIO_v2.py#L17)

    Class containing camera data and functions

Example:

    #initialization
    kwargs = {'cameraID': 'c1', 'rawPath': 'example.aiii', 'nFrames': 1, 'startFrame', 0}
    argusObj = cameraIO(**kwargs)

# cameraIO class methods
Methods are listed in alphabetical order.

### **`deBayer`**
**deBayer(self, rgb = False, parallel = False)**
[source](https://github.com/Coastal-Imaging-Research-Network/coastalimagelib/blob/33345ad5fd8dabfb5935430aa0880ae32601007d/src/coastalimagelib/argusIO_v2.py#L127)

    deBayers a raw frame utilizing the package opencv
        
    Use this function for debayering into an RGB or gray image output

    Deletes from memory the frame that you don't need (eg deletes rgb if rgb =False)

### **`readAIIIrawFullFrame`**
**readAIIIrawFullFrame**
[source](https://github.com/Coastal-Imaging-Research-Network/coastalimagelib/blob/33345ad5fd8dabfb5935430aa0880ae32601007d/src/coastalimagelib/argusIO_v2.py#L68)

    This function reads AIII raw files and populates the self.raw object
    by reading the *.raw file frame by frame and adding each to the multi-
    dimensional array without cropping the frames

    Attributes:
        self.raw: (ndarray) contains all raw sensor data from one camera,
            read from self.rawPath

### **`readHeaderLines`**
**readHeaderLines**
[source](https://github.com/Coastal-Imaging-Research-Network/coastalimagelib/blob/33345ad5fd8dabfb5935430aa0880ae32601007d/src/coastalimagelib/argusIO_v2.py#L40)

    Reads the header lines of a .raw file to obtain metadata to
    feed into deBayering function

### **`readRaw`**
**readRaw**
[source](https://github.com/Coastal-Imaging-Research-Network/coastalimagelib/blob/33345ad5fd8dabfb5935430aa0880ae32601007d/src/coastalimagelib/argusIO_v2.py#L28)

    This function is utilized for opening *.raw Argus files prior to a debayering task,
    and adds the

    Must call this function before calling any debayering functions

# simple example using cameraIO class

    #initialization
    kwargs = {'cameraID': 'c1', 'rawPath': 'example.aiii', 'nFrames': 1, 'startFrame', 0}
    argusObj = cameraIO(**kwargs)

    argusObj.readRaw()
    argusObj.deBayer()
