``## Overview
The Devices class handles a list of device

### Methods :
Count();
> Returns the amount devices in this list

<_string_> ToString ();
> Prints a litte text on the compter display about the connected devices
> 

Clear();
> Clears the liist
> 

<Value:<_number_> GetLogic(LogicType:<_string_>,_batchMode_:<_number_>);
> 

SetLogic(LogicType:<_string_>,<Value:<_number_>);
> 

### Example:
> A basic Class library
## IDevices.loxlib
```shell
class IDevices
{
  var type;
  var name;
  var list;
  GetList(type,name)
  {
    this.name = name;
    this.type = type;
    this.list = Motherboard.GetDevicesByTypeName(type,name);
  }
}

enum BatchMode
{
  Average = 0,
  Sum = 1,
  Minimum = 2,
  Maximum = 3
}

class IDevice
{
  var device;
  init(newDevice)
  {
    this.device = newDevice;
  }
  GetLogic(logic)
  {
    retval = this.device.GetLogic(logic);
  }  
  SetLogic (logic,value)
  {
    this.device.SetLogic(logic,value);
  }
}
```
## IOnOff.loxlib
```shell
class IOnOff 
{
  On ()
  {
    if (this.device.GetLogic("On") == 0)
      this.device.SetLogic("On",1);
  }
  Off ()
  {
    if (this.device.GetLogic("On") == 1)
      this.device.SetLogic("On",0);
  }
  SetOn (value)
  {
    if (this.device.GetLogic("On") != value)
      this.device.SetLogic("On",value);
  }
}
```
## IColor.loxlib
```shell
enum Color
  {
    Blue = 0, 
    Gray = 1,
    Green = 2, 
    Orange = 3, 
    Red = 4, 
    Yellow = 5, 
    White = 6, 
    Black = 7, 
    Brown = 8, 
    Khaki = 9, 
    Pink = 10, 
    Purple = 11
  }

class IColor
{
  SetColor (color)
  {
    var t = typeof(color);

    if (t == typeof(Color))
      this.device.SetLogic ("Color",color.Value);
    else if (t == typeof(0)) 
      this.device.SetLogic ("Color",color);

    else Console.Error("SetColor (); : Only Color or Number as parameter are supported."); 

  }
}
```
## ILock.loxlib
```shell
class ILock 
{
  Lock ()
  {
    this.device.SetLogic("Lock",1);
  }
  Unlock ()
  {
    this.device.SetLogic("Lock",0);
  }
  SetLock (value)
  {
    this.device.SetLogic("Lock",value);
  }
}
```
## StructureDiode.loxlib
```shell
using "IDevices","IOnOff","IColor","ILock";

class StructureDiode : IDevice
{
  mixin 
    IOnOff,
    IColor,
    ILock;
}
```
## test.lox 
```shell
using "StructureDiode";

var ledList = Motherboard.GetDevicesByName ("LED");
print (l.ToString());
var led = StructureDiode(ledList[0]);
led.SetColor (Color.Blue);
fun Start()
{
  Console.Log("Start called");
  led.On();
  sleep (3);
  led.Off();
  sleep (5);
  led.On();
  Console.Log("Start done");
}
```