#General Purpose I/O
This is a collection of one bit inputs and outputs.  They can be found on both the BeagleBone Black and the Raspberry Pi and probably most other embedded computers.

The following types are defined:

```Ada
   type GPIO_record is abstract tagged limited null record;
   type GPIO is access all GPIO_record'Class;
   type direction is (input, output);
```

The abstract base class offers the following methods:

```Ada
   procedure configure(self : in out GPIO_record;
                       pin : string; port : string; dir : direction) is abstract;
   --
   -- Not all GPIOs have an associated pin control file.  Some pins are dedicated
   -- to GPIO and have no other function.
   --
   procedure configure(self : in out GPIO_record;
                       port : string; dir : direction) is abstract;
   --
   -- Set the value of an output GPIO.
   --
   procedure set(self : GPIO_record; value : bit) is abstract;
   --
   -- Read the value of an input GPIO.
   --
   function get(self : GPIO_record) return bit is abstract;
```