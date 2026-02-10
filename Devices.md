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
> none
## StrctureDiode.loxlib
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