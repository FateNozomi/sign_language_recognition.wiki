**Can I use the Kinect for Windows SDK with my Kinect for Xbox 360?**

The Kinect for Windows SDK has been designed for the Kinect for Windows hardware and application development is only licensed with use of the Kinect for Windows sensor. We do not recommend the use of  Kinect for Xbox 360 in the development of Kinect for Windows applications. Developers should plan to transition to Kinect for Windows hardware for development purposes and should expect that their users will also be using Kinect for Windows hardware.

**What's the difference between the Kinect for Windows sensor and the Xbox sensor?**

The Kinect for Windows sensor  is a fully-tested and supported Kinect experience on Windows with features such as “near mode,” skeletal tracking control, API improvements, and improved USB support across a range of Windows computers and  Windows-specific 10’ acoustic models.

The sensor was specifically designed to be used with PCs, with a shortened USB cable to ensure reliability across a broad range of computers, and the inclusion of a small dongle to improve coexistence with other USB peripherals.

Kinect for Xbox 360, on the other hand, was built for and tested with the Xbox 360 only, not with any other platform, which is why it is not licensed for general commercial use, supported, or under warranty when used on any other platform.

Finally, Microsoft has a large team of engineers that is dedicated to continual improvements of the hardware and software associated with Kinect for Windows, and is committed to providing ongoing access to Microsoft's deep investment in human tracking and speech recognition.

Source: https://social.msdn.microsoft.com/Forums/en-US/431dbec2-3533-4444-842d-93e83fae5b2b/xbox-kinect-vs-windows-kinect?forum=kinectsdk

**Kinect for XBOX 360 sensor output:**

    depthVid = videoinput('kinect',2);
    depthSrc = getselectedsource(depthVid)

    depthSrc = 

       Display Summary for Video Source Object:

          General Settings:
            Parent = [1x1 videoinput]
            Selected = on
            SourceName = Depth Source
            Tag = [0x0 string]
            Type = videosource

          Device Specific Properties:
            Accelerometer = [0.068376 -1.0159 0.04884]
            CameraElevationAngle = 0
            FrameRate = 15
            IREmitter = on

**Kinect for Windows Sensor V1 output:**

    depthVid = videoinput('kinect',2);
    depthSrc = getselectedsource(depthVid)

    depthSrc = 

    Display Summary for Video Source Object:

      General Settings:
        Parent = [1x1 videoinput]
        Selected = on
        SourceName = Depth Source
        Tag = 
        Type = videosource

      Device Specific Properties:
        Accelerometer = [-0.008547 -0.98046 -0.11966]
        BodyPosture = Standing
        CameraElevationAngle = 9
        DepthMode = Default
        FrameRate = 30
        IREmitter = on
        SkeletonsToTrack = [1x0 double]
        TrackingMode = Off
