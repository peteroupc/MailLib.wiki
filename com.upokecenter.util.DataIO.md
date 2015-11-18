# com.upokecenter.util.DataIO

    public final class DataIO extends Object

Contains static methods for converting byte arrays and data streams to byte
 readers and byte writers.
## Methods

* `static IByteReader ToTransform(byte[] bytes)`<br>
 Not documented yet.
* `static IByteReader ToTransform(byte[] bytes,
           int offset,
           int length)`<br>
 Wraps a portion of a byte array into a byte reader.
* `static IByteReader ToTransform(InputStream input)`<br>
 Not documented yet.
* `static IWriter ToWriter(IByteWriter output)`<br>
 Not documented yet.
* `static IWriter ToWriter(OutputStream output)`<br>
 Not documented yet.

## Method Details

### ToTransform
    public static IByteReader ToTransform(byte[] bytes)
Not documented yet. <p>In the .NET implementation, this method is
 implemented as an extension method to any object implementing byte[]
 and can be called as follows: <code>bytes.ToTransform()</code>. If the
 object's class already has a ToTransform method with the same
 parameters, that method takes precedence over this extension
 method.</p>

**Parameters:**

* <code>bytes</code> - Not documented yet.

**Returns:**

* An ITransform object.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>bytes</code> is null.

### ToTransform
    public static IByteReader ToTransform(byte[] bytes, int offset, int length)
Wraps a portion of a byte array into a byte reader. <p>In the .NET
 implementation, this method is implemented as an extension method to
 any object implementing byte[] and can be called as follows:
 <code>bytes.ToTransform(offset, length)</code>. If the object's class
 already has a ToTransform method with the same parameters, that
 method takes precedence over this extension method.</p>

**Parameters:**

* <code>bytes</code> - A byte array.

* <code>offset</code> - Zero-based index to the start of the portion of the byte array
 to read.

* <code>length</code> - Length of the portion of the byte array to read.

**Returns:**

* An ITransform object.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>bytes</code> is null.

* <code>IllegalArgumentException</code> - Either <code>offset</code> or <code>length</code> is less
 than 0 or greater than <code>bytes</code> 's length, or <code>bytes</code> 's
 length minus <code>offset</code> is less than <code>length</code>.

### ToTransform
    public static IByteReader ToTransform(InputStream input)
Not documented yet. <p>In the .NET implementation, this method is
 implemented as an extension method to any object implementing InputStream
 and can be called as follows: <code>input.ToTransform()</code>. If the
 object's class already has a ToTransform method with the same
 parameters, that method takes precedence over this extension
 method.</p>

**Parameters:**

* <code>input</code> - Not documented yet.

**Returns:**

* An ITransform object.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>input</code> is null.

### ToWriter
    public static IWriter ToWriter(OutputStream output) throws IOException
Not documented yet. <p>In the .NET implementation, this method is
 implemented as an extension method to any object implementing InputStream
 and can be called as follows: <code>output.ToWriter()</code>. If the
 object's class already has a ToWriter method with the same
 parameters, that method takes precedence over this extension
 method.</p>

**Parameters:**

* <code>output</code> - Not documented yet.

**Returns:**

* An IWriter object.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>output</code> is null.

* <code>IOException</code>

### ToWriter
    public static IWriter ToWriter(IByteWriter output) throws IOException
Not documented yet. <p>In the .NET implementation, this method is
 implemented as an extension method to any object implementing
 IByteWriter and can be called as follows: <code>output.ToWriter()</code>.
 If the object's class already has a ToWriter method with the same
 parameters, that method takes precedence over this extension
 method.</p>

**Parameters:**

* <code>output</code> - Not documented yet.

**Returns:**

* An IWriter object.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>output</code> is null.

* <code>IOException</code>
