# com.upokecenter.util.ArrayWriter

    public final class ArrayWriter extends Object implements IWriter

A growable array of bytes.
## Methods

* `ArrayWriter()`<br>
 Initializes a new instance of the ArrayWriter class.
* `ArrayWriter(int initialSize)`<br>
 Initializes a new instance of the ArrayWriter class.
* `byte[] ToArray()`<br>
 Generates an array of all bytes written so far to it.
* `void write(byte[] src,
     int offset,
     int length)`<br>
 Not documented yet.
* `void write(int byteValue)`<br>
 Not documented yet.

## Constructors

* `ArrayWriter()`<br>
 Initializes a new instance of the ArrayWriter class.
* `ArrayWriter(int initialSize)`<br>
 Initializes a new instance of the ArrayWriter class.

## Method Details

### ArrayWriter
    public ArrayWriter()
Initializes a new instance of the ArrayWriter class.
### ArrayWriter
    public ArrayWriter(int initialSize)
Initializes a new instance of the ArrayWriter class.

**Parameters:**

* <code>initialSize</code> - A 32-bit signed integer.

### ToArray
    public byte[] ToArray()
Generates an array of all bytes written so far to it.

**Returns:**

* A byte array.

### write
    public void write(int byteValue)
Not documented yet.

**Specified by:**

* <code>write</code>&nbsp;in interface&nbsp;<code>IByteWriter</code>

**Parameters:**

* <code>byteValue</code> - A 32-bit signed integer.

### write
    public void write(byte[] src, int offset, int length)
Not documented yet.

**Specified by:**

* <code>write</code>&nbsp;in interface&nbsp;<code>IWriter</code>

**Parameters:**

* <code>src</code> - Byte array containing the data to write.

* <code>offset</code> - A 32-bit signed integer.

* <code>length</code> - Another 32-bit signed integer.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>src</code> is null.

* <code>IllegalArgumentException</code> - Either "offset" or "length" is less than 0
 or greater than "src"'s length, or "src"'s length minus "offset" is
 less than "length".
