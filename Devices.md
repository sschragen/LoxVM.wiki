## Overview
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

<LogicType:<_string_> GetType();
> 

<Value:<_number_> GetLogic(LogicType:<_string_>,_batchMode_:<_number_>);
> 

SetLogic(LogicType:<_string_>,<Value:<_number_>);
> 

### Example:
> none
 

               (ClassTypeCompilette.InitMethodName.String, Value.New(InitInstance, 1, 0)),

                (nameof(Add), Value.New(Add, 1, 1)),

                (nameof(SetLogic), Value.New(SetLogic, 1, 2)),
                (nameof(GetLogic), Value.New(GetLogic, 1, 2))