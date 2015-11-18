# com.upokecenter.util.DataIO

    public final class DataIO extends Object

Not documented yet.
## Methods

* `static IByteReader ToTransform(byte[] bytes)`<br>
 Not documented yet.
* `static IByteReader ToTransform(byte[] bytes,
           int offset,
           int length)`<br>
 Not documented yet.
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
Not documented yet. <p>In the .NET implementation, this method is
 implemented as an extension method to any object implementing byte[]
 and can be called as follows: <code>bytes.ToTransform(offset,
 length)</code>. If the object's class already has a ToTransform method
 with the same parameters, that method takes precedence over this
 extension method.</p>

**Parameters:**

* <code>bytes</code> - Not documented yet.

* <code>offset</code> - Not documented yet.

* <code>length</code> - Not documented yet. (3).

**Returns:**

* An ITransform object.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>bytes</code> is null.

* <code>IllegalArgumentException</code> - Either "offset" or "length" is less than 0
 or greater than "bytes"'s length, or "bytes"'s length minus "offset"
 is less than "length".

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
