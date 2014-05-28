Additional Header Content

> *This is preliminary documentation and is subject to change.*

`Increment` method incriments the stored number by a specified *step*.

1. Item 1.
2. Item 2.

see [Int32](http://msdn2.microsoft.com/en-us/library/td2s409d)

seealso 


**Namespace:** [TestNamespace](TestNamespace)<br/>
**Assembly:** test (in test.dll) Version: 0.0.0.0

####Syntax

C#
``` C#
public void Increment(
	int step
)
```

VB
``` VB
Public Sub Increment( 
	step As Integer
)
```

**Parameters**<br/>
- *step*
 - Type: [System.Int32](http://msdn2.microsoft.com/en-us/library/td2s409d)<br/>specified step

**Field Value**<br/>
Type: <br/>
The Name property gets/sets the _name data member.

**Return Value**<br/>
Type: <br/>
Returns nothing

####Exceptions

| Exception | Condition |
|---|---|
| [Exception](http://msdn2.microsoft.com/en-us/library/c18k6c59) | Thrown when... |

####Remarks
You may have some additional information about this class.

####Examples
This sample shows how to call the GetZero method. 
``` C#
class TestClass 
{
    static int Main() 
    {
        return GetZero();
    }
}
```

####.NET Framwork Security
| Permission | Description |
|---|---|
| [System.Security.PermissionSet](http://msdn2.microsoft.com/en-us/library/9369377y) | Everyone can access this method. |


####See Also
- [StoredNumber Class](TestNamespace.StoredNumber Class)
- [Increment Overload](TestNamespace.StoredNumber.Increment)
- [TestNamespace Namespace](TestNamespace)
- [System.Int64](http://msdn2.microsoft.com/en-us/library/6yy583ek)

