## Overview
The Devices class handles a list of device

### Methods :
Count();
> Returns the amount devices in this list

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
 

               (ClassTypeCompilette.InitMethodName.String, Value.New(InitInstance, 1, 0)),
                (nameof(ToString), Value.New(ToString, 1, 0)),
                (nameof(Count), Value.New(Count, 1, 0)),
                (nameof(Add), Value.New(Add, 1, 1)),
                (nameof(Clear), Value.New(Clear, 1, 0)),
                (nameof(SetLogic), Value.New(SetLogic, 1, 2)),
                (nameof(GetLogic), Value.New(GetLogic, 1, 2))