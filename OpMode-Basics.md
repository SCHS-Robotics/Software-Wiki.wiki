## The Standard OpMode
As of the 2016-2017 season, the easiest way to create a new OpMode is the following:
1. In Android Studio, navigate to FtcRobotController > java > org.firstinspires.ftc.robotcontroller > external.samples
2. Find the "TemplateOpMode_Iterative" class (not the "Linear" one) and copy it.
3. Paste in your org.firstinspires.ftc.teamcode package and give it a new name.
4. Read the comments. They explain the basics.

Thank you for being interested in the standard OpMode. Now stop. Please. Why? Because it sucks. Let me explain:
* `loop()` is the method where you put your actual instructions. This method is called constantly - as soon as it finishes it starts again, until you hit stop. This comes with some caveats:
  * In addition to running your code, the robot controller must also manage other things such as listening for when the stop button is pressed and updating telemetry on the driver station. These things are only done in between loops.
  * As a result you are forced to format your code in such a way that `loop()` is consistently looping. This means no while loops or sleeps that take a significant amount of time.
  * This is bad for autonomous. It is extremely convenient to use while loops in autonomous code (for example, `while(robotDoesNotSeeWhiteTape())`), and not doing so means it will be more difficult and take longer to write code.
  * For TeleOp, this is ok, because you want to constantly be looping through checks for button presses. But what if you want to incorporate autonomous code in TeleOp?

Time to bow down to the Linear OpMode!