> must override hascode method whenever you override equal method

According to Java doc:
> Objects that are equal must have the same hashcode

Hashcode allows algorithms and data-structures put object in compartments (bucket). And when they want to look for them and they just look for this bucket.

> A good hashcode must return unequal hashcode for unequal objects.

> Make sure the fields are used in hashcode method is immutable (it means _value of fields not changed_) such as id 

