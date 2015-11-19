# com.upokecenter.util.ArrayWriter

    public final class ArrayWriter extends java.lang.Object implements IWriter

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

* <code>offset</code> - A zero-based index showing where the desired portion of <code>src</code> begins.

* <code>length</code> - The number of elements in the desired portion of <code>src</code>
 (but not more than <code>src</code> 's length).

**Throws:**

* <code>java.lang.NullPointerException</code> - The parameter <code>src</code> is null.

* <code>java.lang.IllegalArgumentException</code> - Either <code>offset</code> or <code>length</code> is less
 than 0 or greater than <code>src</code> 's length, or <code>src</code> 's
 length minus <code>offset</code> is less than <code>length</code>.
