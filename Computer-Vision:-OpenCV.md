One option for OpenCV is to use [FTCVision](https://github.com/lasarobotics/FTCVision). The only problem is that it has not been updated in a while, and we here at SCHS do not have any experience using it.

You may follow the directions below to use the OpenCV library by itself:
1. Go to [opencv.org](http://opencv.org), click on Releases, and click on Android Pack. Download.
2. Follow [these directions](https://stackoverflow.com/a/27421494) to add OpenCV to the FTC Robot Controller. Perform steps 4 and 5 on both the FtcRobotController and TeamCode modules. Don't worry about the notes that come after step 6.
3. Edit FtcRobotControllerActivity (FtcRobotController > Java > org.firstinspires.ftc.robotcontroller > internal)