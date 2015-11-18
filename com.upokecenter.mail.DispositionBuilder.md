# com.upokecenter.mail.DispositionBuilder

    public class DispositionBuilder extends java.lang.Object

Description of DispositionBuilder.
## Methods

* `DispositionBuilder()`<br>
 Initializes a new instance of the DispositionBuilder class.
* `DispositionBuilder(ContentDisposition mt)`<br>
 Initializes a new instance of the DispositionBuilder class.
* `DispositionBuilder(java.lang.String type)`<br>
 Initializes a new instance of the DispositionBuilder class.
* `java.lang.String getDispositionType()`<br>
 Gets this value's disposition type, such value, such as "inline" or
 "attachment".
* `boolean isMultipart()`<br>
 Gets a value indicating whether this is a multipart media type.
* `boolean isText()`<br>
 Gets a value indicating whether this is a text media type.
* `DispositionBuilder RemoveParameter(java.lang.String name)`<br>
 Removes a parameter from this content disposition.
* `void setDispositionType(java.lang.String value)`<br>
* `DispositionBuilder SetDispositionType(java.lang.String str)`<br>
 Sets the disposition type, such as "inline".
* `DispositionBuilder SetParameter(java.lang.String name,
            java.lang.String value)`<br>
 Sets a parameter of this content disposition.
* `ContentDisposition ToDisposition()`<br>
 Converts this object to an immutable ContentDisposition object.
* `java.lang.String toString()`<br>
 Converts this object to a text string.

## Constructors

* `DispositionBuilder()`<br>
 Initializes a new instance of the DispositionBuilder class.
* `DispositionBuilder(ContentDisposition mt)`<br>
 Initializes a new instance of the DispositionBuilder class.
* `DispositionBuilder(java.lang.String type)`<br>
 Initializes a new instance of the DispositionBuilder class.

## Method Details

### DispositionBuilder
    public DispositionBuilder()
Initializes a new instance of the DispositionBuilder class.
### DispositionBuilder
    public DispositionBuilder(ContentDisposition mt)
Initializes a new instance of the DispositionBuilder class.

**Parameters:**

* <code>mt</code> - A ContentDisposition object.

**Throws:**

* <code>java.lang.NullPointerException</code> - The parameter <code>mt</code> is null.

### DispositionBuilder
    public DispositionBuilder(java.lang.String type)
Initializes a new instance of the DispositionBuilder class.

**Parameters:**

* <code>type</code> - A string object.

### getDispositionType
    public final java.lang.String getDispositionType()
Gets this value's disposition type, such value, such as "inline" or
 "attachment".

**Returns:**

* This value's disposition type, such value, such as "inline" or
 "attachment".

### setDispositionType
    public final void setDispositionType(java.lang.String value)
### isText
    public final boolean isText()
Gets a value indicating whether this is a text media type.

**Returns:**

* True if this is a text media type; otherwise, false.

### isMultipart
    public final boolean isMultipart()
Gets a value indicating whether this is a multipart media type.

**Returns:**

* True if this is a multipart media type; otherwise, false.

### ToDisposition
    public ContentDisposition ToDisposition()
Converts this object to an immutable ContentDisposition object.

**Returns:**

* A MediaType object.

### SetDispositionType
    public DispositionBuilder SetDispositionType(java.lang.String str)
Sets the disposition type, such as "inline".

**Parameters:**

* <code>str</code> - A string object.

**Returns:**

* This instance.

**Throws:**

* <code>java.lang.NullPointerException</code> - The parameter <code>str</code> is null.

### RemoveParameter
    public DispositionBuilder RemoveParameter(java.lang.String name)
Removes a parameter from this content disposition.

**Parameters:**

* <code>name</code> - The parameter to remove. The name is compared case
 insensitively.

**Returns:**

* This instance.

**Throws:**

* <code>java.lang.NullPointerException</code> - The parameter <code>name</code> is null.

### SetParameter
    public DispositionBuilder SetParameter(java.lang.String name, java.lang.String value)
Sets a parameter of this content disposition.

**Parameters:**

* <code>name</code> - Name of the parameter to set. If this name already exists
 (compared case-insensitively), it will be overwritten.

* <code>value</code> - Value of the parameter to set.

**Returns:**

* This instance.

**Throws:**

* <code>java.lang.NullPointerException</code> - Either <code>value</code> or <code>name</code> is null.

* <code>java.lang.IllegalArgumentException</code> - The parameter <code>name</code> is empty, or it isn't a
 well-formed parameter name.

### toString
    public java.lang.String toString()
Converts this object to a text string.

**Overrides:**

* <code>toString</code>&nbsp;in class&nbsp;<code>java.lang.Object</code>

**Returns:**

* A string representation of this object.
