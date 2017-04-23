## Keeping Track of Modules
**Challenge**: When you plug in and scan for modules on the Robot Controller phone, they show up in no particular order. THE ORDER DOES NOT MATCH THE USB PORT ORDER.

If you have more than one motor controller or other module, how do you tell which is which?

**Solution**: LABEL YOUR MODULES WITH THEIR SERIAL NUMBER
1. Plug in each module one at a time and look at the serial number
2. Label it. The last 4 characters will probably suffice.
3. It’s pretty easy and will pay off at the beginning of the season when electronics are constantly changing.


## Changing the Configuration File
**Challenge**: In order to edit a configuration file on the phone, you have to deal with navigating through the file structure and typing on a phone keyboard.

**Solution**: Edit it on a computer.

0. If you are on a Mac, download Android File Transfer.
1. Plug in the phone to your computer and make sure the phone is set up to transfer media.
2. Find the “FIRST” folder on the phone and find the xml file with the name of your configuration. Drag to somewhere on your computer. Drag back to the phone when done editing.
3. You have the entire configuration file in front of you with super intuitive organization!

![](/SCHS-Robotics/Software-Wiki/blob/master/Images/XmlConfigurationFile.png)


## Using I2C ("eye squared see") Sensors
**Challenge**: OMFG WHY ARE THESE SENSORS RETURNING JUNK DATA?!?!?

You are in the right place if you are using more than one of the same sensor, and it plugs into the I2C port on the Device interface Module.

How I2C works: It communicates with each sensor via its I2C address. All sensors of the same type (Color, Range, etc.) have the same I2C address by default. If you have more than one, it can’t differentiate between them.

**Solution Part 1**: Change the I2C addresses of the sensors. If the sensors already are set with different I2C addresses, skip to Solution Part 2.

0. Download Core Device Discovery.
1. Swap out the mini to micro USB cable on the Core Power Module with a mini to regular USB cable. Plug it in to your computer.
2. Turn the power on, open Core Device Discovery, and click “Refresh.”
3. Find the Device Interface Module and click “Advanced.”
4. Make sure only the sensor you want to change is plugged in. Find the “Address List” and click “Refresh List.”
5. Under “Change Address,” enter the current address you see under “Address List” and enter a new address. The new address doesn’t matter too much. You may simply add 1 to the first digit (after the 0x), for example.
6. Do this for any I2C sensors if you are using more than one. You can leave one unchanged, they just have to be different from each other.
7. LABEL EACH SENSOR WITH ITS I2C ADDRESS.

**Solution Part 2**: Specify the I2C address of each sensor in the code (this is why labeling is important).

```Java
ColorSensor colorSensor1;
I2cAddr colorSensor1I2c = I2cAddr.create8bit(0x4c);// replace "0x4c" with the actual address

colorSensor1 = hardwareMap.colorSensor.get("colorSensor1");
colorSensor1.setI2cAddress(colorSensor1I2c);
```