## Overview
The Device class handles one device

### Methods :
init(<number>);
> Returns the amount of connected devices on the Network

<_string_> ToString ();
> Prints a litte text on the compter display about the connected devices
> 

<DeviceName:_string_> GetName ();
> 
> 

<LogicType:<_string_> GetType();
> 

<Value:<_number_> GetLogic(LogicType:<_string_>);
> 

SetLogic(LogicType:<_string_>,<Value:<_number_>);
> 

<_number_> TotalSlots();
> 
<_string_> ReadSlotType(_SlotNo_);
> 
<_number_> ReadSlot(_SlotNo_,_string_);
> 
<_[Device](Device)_> GetTarget();
> 

### Example:
> none
