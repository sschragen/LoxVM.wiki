## Overview
The Motherboard class serves information about the connected devices 

### Methods :
<_number_> Count();
> Returns the amount of connected devices on the Network

Print ();
> Prints a litte text on the compter display about the connected devices
> 

<_[Device](Device)_> GetDevice (<_number_>);
> 
> 

<_[DeviceList](DeviceList)_> GetDevicesByName (<_string_>);
> 

<_[DeviceList](DeviceList)_> GetDevicesByType (<_string_>);
> 

<_[DeviceList](DeviceList)_> GetDevicesByTypeName (<_string_>,<_string_>);
> 

<_[DeviceList](DeviceList)_> GetAllDevices ();
> 

<_number_> Hash (<_string_>);
> 

### Example:
#### Blink.lox
```shell
Console.Clear();
var ledList = Motherboard.GetDevicesByTypeName("StructureDiode","LED");

ledList.SetLogic("Color",0); //blue
ledList.SetLogic("On",1); 
var i;
for (i=1; i<20; i = i+1)
{
   sleep (1); // 1 second
   ledList[0].SetLogic("On",0);
   sleep (1); // 1 second
   ledList[0].SetLogic("On",1);
}
```
