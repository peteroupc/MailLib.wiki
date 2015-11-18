# com.upokecenter.util.ArrayWriter

    public final class ArrayWriter extends Object implements IWriter

A growable array of bytes.
## Methods

* `ArrayWriter()`<br>
 Initializes a new instance of the ArrayWriter class.
* `ArrayWriter(int initialSize)`<br>
 Initializes a new instance of the ArrayWriter class.
* `byte[] ToArray()`<br>
 Not documented yet.
* `void write(byte[] src,
     int offset,
     int length)`<br>
 Not documented yet.
* `void write(int byteValue)`<br>
 Writes an 8-bit byte to a data source.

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
Not documented yet.

**Returns:**

* A byte array.

### write
    public void write(int byteValue)
<span class='descfrmTypeLabel'>Description copied from interface:&nbsp;<code>IByteWriter</code></span>

**Specified by:**

* <code>write</code>&nbsp;in interface&nbsp;<code>IByteWriter</code>

**Parameters:**

* <code>byteValue</code> - Byte to write to the data source. Only the lower 8 bits of this
 value are used.

### write
    public void write(byte[] src, int offset, int length)
<span class='descfrmTypeLabel'>Description copied from interface:&nbsp;<code>IWriter</code></span>

**Specified by:**

* <code>write</code>&nbsp;in interface&nbsp;<code>IWriter</code>
