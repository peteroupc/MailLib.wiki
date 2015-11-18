# com.upokecenter.util.DataIO

    public final class DataIO extends java.lang.Object

Not documented yet.
## Methods

* `static ITransform ToTransform(byte[] bytes)`<br>
 Not documented yet.
* `static ITransform ToTransform(byte[] bytes,
           int offset,
           int length)`<br>
 Not documented yet.
* `static ITransform ToTransform(java.io.InputStream input)`<br>
 Not documented yet.
* `static IWriter ToWriter(IByteWriter output)`<br>
 Not documented yet.
* `static IWriter ToWriter(java.io.OutputStream output)`<br>
 Not documented yet.

## Method Details

### ToTransform
    public static ITransform ToTransform(byte[] bytes)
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

* <code>java.lang.NullPointerException</code> - The parameter <code>bytes</code> is null.

### ToTransform
    public static ITransform ToTransform(byte[] bytes, int offset, int length)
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

* <code>java.lang.NullPointerException</code> - The parameter <code>bytes</code> is null.

### ToTransform
    public static ITransform ToTransform(java.io.InputStream input)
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

* <code>java.lang.NullPointerException</code> - The parameter <code>input</code> is null.

### ToWriter
    public static IWriter ToWriter(java.io.OutputStream output) throws java.io.IOException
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

* <code>java.lang.NullPointerException</code> - The parameter <code>output</code> is null.

* <code>java.io.IOException</code>

### ToWriter
    public static IWriter ToWriter(IByteWriter output) throws java.io.IOException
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

* <code>java.lang.NullPointerException</code> - The parameter <code>output</code> is null.

* <code>java.io.IOException</code>
