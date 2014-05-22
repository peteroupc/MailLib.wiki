# com.upokecenter.util.ArrayWriter

    public final class ArrayWriter extends java.lang.Object

A lightweight version of MemoryStream, since it doesn't derive from
 InputStream and doesn't use IO exceptions.
## Methods

* `ArrayWriter()`<br>
* `ArrayWriter(int initialSize)`<br>
* `int getPosition()`<br>
  Gets a value not documented yet.
* `int ReadBytes(byte[] src,
         int offset,
         int length)`<br>
  Not documented yet.
* `void SetLength(int length)`<br>
  Not documented yet.
* `void setPosition(int value)`<br>
* `byte[] ToArray()`<br>
* `void WriteBytes(byte[] src,
          int offset,
          int length)`<br>
  Not documented yet.

## Constructors

* `ArrayWriter()`<br>
* `ArrayWriter(int initialSize)`<br>

## Method Details

### SetLength
    public void SetLength(int length)
Not documented yet.

**Parameters:**

* <code>length</code> - A 32-bit signed integer.

### getPosition
    public int getPosition()
Gets a value not documented yet.

**Returns:**

* A value not documented yet.

### setPosition
    public void setPosition(int value)
### ToArray
    public byte[] ToArray()
### ReadBytes
    public int ReadBytes(byte[] src,
            int offset,
            int length)
Not documented yet.

**Parameters:**

* <code>src</code> - A byte array.

* <code>offset</code> - A 32-bit signed integer. (2).

* <code>length</code> - A 32-bit signed integer. (3).


**Returns:**

* A 32-bit signed integer.

### WriteBytes
    public void WriteBytes(byte[] src,
              int offset,
              int length)
Not documented yet.

**Parameters:**

* <code>src</code> - A byte array.

* <code>offset</code> - A 32-bit signed integer.

* <code>length</code> - A 32-bit signed integer. (2).

