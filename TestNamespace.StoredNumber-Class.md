Additional Header Content

> *<font color="red">This is preliminary documentation and is subject to change.</font>*

Tests whether sandcastle can handle all c# tags as defined at http://msdn2.microsoft.com/en-us/library/5ast78ax.aspx. Comments of method "Increment (int step)" include almost all tags. Method "Swap" is used to test generics tags, such as "typeparam". 

#### Thread Safety
Any public **static** (**Shared** in Visual Basic) members of this type are thread safe. Any instance members are not guaranteed to be thread safe.

#### Inheritance Hierarchy
- [System.Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b)
  - **TestNamespace.StoredNumber**

#### Syntax
C#
```C#
   [SerializableAttribute]
   public class StoredNumber
```
VB
```VB
   <SerializableAttribute>
   Public Class StoredNumber
```

The **StoredNumber** type exposes the following members.			

#### Constructors
|  | Name | Description |
|---|---|---|
| ![Public method](pubmethod.gif) | [StoreNumber](./T_TestNamespace_StoredNumber__ctor) | Initializes the stored number class with a starting value. |

#### Methods
|  | Name | Description |
|---|---|---|
| ![Public method](pubmethod.gif) | [Dec()](./TestNamespace.StoredNumber.Dec ) |  |
| ![Public method](pubmethod.gif) | [Dec(Int32)](./TestNamespace.StoredNumber.Dec(Int32) ) | dec by a specified step |
| ![Public method](pubmethod.gif) | [Equals](http://msdn2.microsoft.com/en-us/library/bsc2ak47) | Determines whether the specified [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b) is equal to the current [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).<br/>(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).) |
| ![Protected method](protmethod.gif) | [Finalize](http://msdn2.microsoft.com/en-us/library/4k87zsw7) | Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.<br/>(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).) |
| ![Public method](pubmethod.gif) | [Increment](./TestNameSpace.StoredNumber.Increment) | Increment method `incriments` the stored number by one. <br/>**Caution**<br/>note description here<br/>This API is preliminary and subject to change. |
| ![Public method](pubmethod.gif) | [Increment(Int32)](./TestNameSpace.StoredNumber.Increment(Int32)) | `Increment` method incriments the stored number by a specified step. |

#### Properties
|  | Name | Description |
|---|---|---|
| ![Public property](pubproperty.gif) | [MyProp](./T_TestNamespace_StoredNumber_MyProp) | see **null** as reference  |
| ![Public property](pubproperty.gif) | [Value](./T_TestNamespace_StoredNumber_Value) | Gets the stored number. |

#### See Also
**Reference**<br/>
[TestNamespace Namespace](Home)