**8097 = EONS**

**EONS TO COME = Eight O Nine Seven's Trademarked Original Code Organization Method for Efficiency**

EONS TO COME is meant to alleviate code organization problems, the biggest of which is the need for duplicating code. The hope is that its legacy will carry on for eons to come, and yes that is kinda stupid but I still like the acronym.

**Challenge**: You have a red autonomous program and a blue autonomous program. They do pretty much the same thing, but the robot goes left on the red alliance where on the blue alliance it goes right, and vice versa. However, you DON'T want to make 2 different OpModes with nearly identical code. And what if you want many slightly different variations for your autonomous program?

**Solution**: Inheritance!

Below is a diagram demonstrating a possible way to organize code for the Velocity Vortex game. You may wonder what "abstract" means, but otherwise it should seem pretty straightforward.

![](/SCHS-Robotics/Software-Wiki/blob/master/Images/SoftwareOrganization.png)

Here's how to implement it in code:

0. It is recommended that you use LinearOpMode as the basis for all of your OpModes, rather than the standard OpMode.
1. Make a class called "BaseOpMode" (better names are welcome) and make it extend LinearOpMode. BUTT WEIGHT! Remember that word "abstract?" BaseOpMode will be an abstract class, meaning it can have anything a regular class can, but is not required to define the ```runOpMode()``` method. This is good, because BaseOpMode will contain a bunch of widely useful variables and methods, but will not define any specific functionality. The purpose of BaseOpMode is to provide more specialized OpModes, things like "Red Autonomous," with generic functionality that doesn't need to be defined every time you make a new OpMode.
    ```Java
    public abstract class BaseOpMode extends LinearOpMode
    ```
2. DO NOT copy the template OpMode. Instead, BaseOpMode will have these basic components:
    * constants
    * variables for hardware devices
    * basic movement methods
    * hardware initialization method(s)
3. Example of BaseOpMode:
    ```Java
    public abstract class BaseOpMode extends LinearOpMode {

    public final static double DEFAULT_FORWARD_SPEED = 0.75;
    public final static double DEFAULT_DIAGONAL_SPEED = 0.85;
    public final static double DEFAULT_SIDEWAYS_SPEED = 0.75;
    public final static double DEFAULT_SPIN_SPEED = 0.75;

    public final static double MIN_SPEED = 0.1;

    public final static double TICKS_PER_CM_FORWARD = 53.6 / 1.5; //Divided by 1.5 because we switched from 60s to 40s
    public final static double TICKS_PER_CM_SIDEWAYS = 72.0 / 1.5;
    public final static double TICKS_PER_CM_DIAGONAL = 88.3 / 1.5;
    public final static double TICKS_PER_DEGREE = 27.5 / 1.5;

    public final static double SERVO_POS_PER_DEGREE = 1.0 / 151.0;

    DcMotor backLeftMotor;
    DcMotor backRightMotor;
    DcMotor frontLeftMotor;
    DcMotor frontRightMotor;
    DcMotor leftLaunchMotor;
    DcMotor rightLaunchMotor;
    DcMotor collectionMotor;
    HashMap<DcMotor, Integer> encoderStartPos = new HashMap<>();
    int wheelEncoderPpr = 1680;
    int launcherEncoderPpr = 112;
    int wheelMaxRpm = 100;//theoretical 110
    int launcherMaxRpm = 1450;//theoretical 1650
    Servo rightFlapServo;
    Servo leftFlapServo;
    Servo rangeServo;
    Servo launcherServo;
    Servo leftLiftServo;
    Servo rightLiftServo;
    ColorSensor rightColorSensor;
    ColorSensor leftColorSensor;
    ColorSensor frontTapeSensor;
    ColorSensor backTapeSensor;
    I2cAddr leftColorI2c = I2cAddr.create8bit(0x3c);
    I2cAddr rightColorI2c = I2cAddr.create8bit(0x4c);
    I2cAddr frontTapeI2c = I2cAddr.create8bit(0x5c);
    I2cAddr backTapeI2c = I2cAddr.create8bit(0x6c);
    RangeSensor rangeSensor;
    //    RangeSensor rightRangeSensor;
    I2cAddr rangeI2c = I2cAddr.create8bit(0x28);
    //    I2cAddr rightRangeI2c = I2cAddr.create8bit(0x38);

    final double leftFlapInitPos = 0.710;
    final double rightFlapInitPos = 0.324;
    final double leftFlapEndPos = 0.512;
    final double rightFlapEndPos = 0.502;
    final double rangeServoInitPos = 0.518;
    final double launcherServoAutoPos = 0.840;
    final double launcherServoShortPos = 0.332;
    final double launcherServoFarPos = launcherServoAutoPos;
    final double launcherServoInitPos = launcherServoAutoPos;
    final double leftLiftInitPos = 0.636;
    final double rightLiftInitPos = 0.210;
    final double leftLiftEndPos = 0.220;
    final double rightLiftEndPos = 0.600;

    final int launchFarServoWaitTime = 23;//milliseconds
    final int launchShortServoWaitTime = 13;//milliseconds

    final double[][] vortexValues = {//FIRST COLUMN MUST BE INCREASING
            {0.328, 0.840},
            {0.370, 0.830},
            {0.396, 0.758},
            {0.417, 0.660},
            {0.438, 0.538},
            {0.474, 0.408},
            {0.505, 0.328},
            {0.547, 0.240}};

    final double vortexTargetWidthLong = 0.34;
    final double vortexTargetWidthShort = 0.479;
    final double minVortexWidth = 0.2;
    final double vortexTargetX = 0.52;
    final Scalar redHsv = new Scalar(243, 166, 166);
    final Scalar blueHsv = new Scalar(148, 166, 142);
    final Scalar redContrastRgb = new Scalar(0, 0, 255, 255);
    final Scalar blueContrastRgb = new Scalar(255, 0, 0, 255);

    private HashMap<String, Object> telemetryData = new HashMap<String, Object>();

    public void logData(String label, Object value) {
        telemetry.addData(label, value);
        telemetryData.put(label, value);
    }

    public void updateTelemetry() {
        updateTelemetry(telemetry);
    }

    @Override
    public void updateTelemetry(Telemetry telemetry) {
        super.updateTelemetry(telemetry);
        if (!FtcRobotControllerActivity.logData.hasMessages(0)) {
            StringBuilder data = new StringBuilder();
            for (String key : telemetryData.keySet()) {
                data.append(key).append(": ").append(telemetryData.get(key)).append("\n");
            }
            FtcRobotControllerActivity.logData.obtainMessage(0, data.toString()).sendToTarget();
            telemetryData.clear();
        }
    }

    public void startLauncher() {
        leftLaunchMotor.setPower(-0.84);
        rightLaunchMotor.setPower(0.84);
    }

    public void stopLauncher() {
        leftLaunchMotor.setPower(0);
        rightLaunchMotor.setPower(0);
    }

    public void liftToLaunch() throws InterruptedException {
        leftLiftServo.setPosition(leftLiftEndPos);
        sleep(launcherServoDelay());
        rightLiftServo.setPosition(rightLiftEndPos);
    }

    public void stopRobot() {
        backLeftMotor.setPower(0);
        backRightMotor.setPower(0);
        frontLeftMotor.setPower(0);
        frontRightMotor.setPower(0);
    }

    public void spinRight(double speed) {
        backLeftMotor.setPower(speed);
        backRightMotor.setPower(speed);
        frontLeftMotor.setPower(speed);
        frontRightMotor.setPower(speed);
    }

    public void spinLeft(double speed) {
        backLeftMotor.setPower(-speed);
        backRightMotor.setPower(-speed);
        frontLeftMotor.setPower(-speed);
        frontRightMotor.setPower(-speed);
    }

    public void goForward(double speed) {
        backLeftMotor.setPower(speed);
        backRightMotor.setPower(-speed);
        frontLeftMotor.setPower(speed);
        frontRightMotor.setPower(-speed);
    }

    public void goBackward(double speed) {
        backLeftMotor.setPower(-speed);
        backRightMotor.setPower(speed);
        frontLeftMotor.setPower(-speed);
        frontRightMotor.setPower(speed);
    }

    public void goLeft(double speed) {
        backLeftMotor.setPower(speed * 1);
        backRightMotor.setPower(speed);
        frontLeftMotor.setPower(-speed);
        frontRightMotor.setPower(-speed * 1);
    }

    public void goRight(double speed) {
        backLeftMotor.setPower(-speed * 1);
        backRightMotor.setPower(-speed);
        frontLeftMotor.setPower(speed);
        frontRightMotor.setPower(speed * 1);
    }

    public void goDiagonalForwardRight(double speed) {
        backLeftMotor.setPower(0);
        backRightMotor.setPower(-speed);
        frontLeftMotor.setPower(speed);
        frontRightMotor.setPower(0);
    }

    public void goDiagonalForwardLeft(double speed) {
        backLeftMotor.setPower(speed);
        backRightMotor.setPower(0);
        frontLeftMotor.setPower(0);
        frontRightMotor.setPower(-speed);
    }

    public void goDiagonalBackwardRight(double speed) {
        backLeftMotor.setPower(-speed);
        backRightMotor.setPower(0);
        frontLeftMotor.setPower(0);
        frontRightMotor.setPower(speed);
    }

    public void goDiagonalBackwardLeft(double speed) {
        backLeftMotor.setPower(0);
        backRightMotor.setPower(speed);
        frontLeftMotor.setPower(-speed);
        frontRightMotor.setPower(0);
    }

    public void resetWheelEncoders() {
        resetEncoders(backLeftMotor, backRightMotor, frontLeftMotor, frontRightMotor);
    }

    public void resetEncoders(DcMotor... motors) {
        for (DcMotor motor : motors) {
            while (motor.getCurrentPosition() != 0)
                motor.setMode(DcMotor.RunMode.STOP_AND_RESET_ENCODER);
            encoderStartPos.put(motor, 0);
        }
        for (DcMotor motor : motors) {
            motor.setMode(DcMotor.RunMode.RUN_USING_ENCODER);
        }
    }

    public double getCurrentRpm(int encoderPpr, DcMotor motor, int waitTime) {
        return ((double) (Math.abs(motor.getCurrentPosition()) - encoderStartPos.get(motor)) / encoderPpr) / (waitTime / 60000.0);
    }

    public void initWheels() {
        backLeftMotor = hardwareMap.dcMotor.get("backLeft");
        backRightMotor = hardwareMap.dcMotor.get("backRight");
        frontLeftMotor = hardwareMap.dcMotor.get("frontLeft");
        frontRightMotor = hardwareMap.dcMotor.get("frontRight");
        backLeftMotor.setMaxSpeed((int) ((wheelMaxRpm * wheelEncoderPpr) / 60.0));
        backRightMotor.setMaxSpeed((int) ((wheelMaxRpm * wheelEncoderPpr) / 60.0));
        frontLeftMotor.setMaxSpeed((int) ((wheelMaxRpm * wheelEncoderPpr) / 60.0));
        frontRightMotor.setMaxSpeed((int) ((wheelMaxRpm * wheelEncoderPpr) / 60.0));
        resetWheelEncoders();
    }

    public void initLauncher() {
        leftLaunchMotor = hardwareMap.dcMotor.get("leftLaunch");
        rightLaunchMotor = hardwareMap.dcMotor.get("rightLaunch");
        leftLaunchMotor.setMaxSpeed((int) ((launcherMaxRpm * launcherEncoderPpr) / 60.0));
        rightLaunchMotor.setMaxSpeed((int) ((launcherMaxRpm * launcherEncoderPpr) / 60.0));
        leftLaunchMotor.setZeroPowerBehavior(DcMotor.ZeroPowerBehavior.FLOAT);
        rightLaunchMotor.setZeroPowerBehavior(DcMotor.ZeroPowerBehavior.FLOAT);
        resetEncoders(leftLaunchMotor, rightLaunchMotor);

        launcherServo = hardwareMap.servo.get("launcherServo");
        launcherServo.setPosition(launcherServoInitPos);
        leftLiftServo = hardwareMap.servo.get("leftLift");
        rightLiftServo = hardwareMap.servo.get("rightLift");
        leftLiftServo.setPosition(leftLiftInitPos);
        rightLiftServo.setPosition(rightLiftInitPos);
    }

    public void initCollection() {
        collectionMotor = hardwareMap.dcMotor.get("collect");
    }

    public void initRange() {
        //        I2cDevice rightRangeDevice = hardwareMap.i2cDevice.get("rightRange");
        I2cDevice rangeDevice = hardwareMap.i2cDevice.get("range");
        //        I2cDeviceSynch rightRangeReader = new I2cDeviceSynchImpl(rightRangeDevice, rightRangeI2c, false);
        I2cDeviceSynch rangeReader = new I2cDeviceSynchImpl(rangeDevice, rangeI2c, false);
        //        rightRangeSensor = new RangeSensor(rightRangeReader);
        rangeSensor = new RangeSensor(rangeReader);

        rangeServo = hardwareMap.servo.get("rangeServo");
        rangeServo.setPosition(rangeServoInitPos);
    }

    public void initTape() {
        frontTapeSensor = hardwareMap.colorSensor.get("frontTape");
        backTapeSensor = hardwareMap.colorSensor.get("backTape");
        frontTapeSensor.setI2cAddress(frontTapeI2c);
        backTapeSensor.setI2cAddress(backTapeI2c);
        frontTapeSensor.enableLed(true);
        backTapeSensor.enableLed(true);

        ColorSensor colorSensor1;
        I2cAddr colorSensor1I2c = I2cAddr.create8bit(0x4c);

        colorSensor1 = hardwareMap.colorSensor.get("colorSensor1");
        colorSensor1.setI2cAddress(colorSensor1I2c);

    }

    public void initButtons() {
        rightColorSensor = hardwareMap.colorSensor.get("rightColor");
        leftColorSensor = hardwareMap.colorSensor.get("leftColor");
        rightColorSensor.setI2cAddress(rightColorI2c);
        leftColorSensor.setI2cAddress(leftColorI2c);
        rightColorSensor.enableLed(false);
        leftColorSensor.enableLed(false);

        rightFlapServo = hardwareMap.servo.get("rightFlap");
        leftFlapServo = hardwareMap.servo.get("leftFlap");
        rightFlapServo.setPosition(rightFlapInitPos);
        leftFlapServo.setPosition(leftFlapInitPos);

        ColorSensor colorSensor1;
        I2cAddr colorSensor1I2c = I2cAddr.create8bit(0x4c);

        colorSensor1 = hardwareMap.colorSensor.get("colorSensor1");
        colorSensor1.setI2cAddress(colorSensor1I2c);
    }

    public void allInit() {
        initWheels();
        initLauncher();
        initCollection();
        initRange();
        initTape();
        initButtons();
    }
    }
    ```



Future topics: Basic Encoders (speed vs power, max rpm, zero power behavior), OpenCV, Buttons and SharedPreferences