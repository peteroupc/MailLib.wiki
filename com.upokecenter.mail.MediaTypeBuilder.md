# com.upokecenter.mail.MediaTypeBuilder

    public final class MediaTypeBuilder extends java.lang.Object

A mutable media type object.
## Methods

* `MediaTypeBuilder()`<br>
 Initializes a new instance of the MediaTypeBuilder class.
* `MediaTypeBuilder(MediaType mt)`<br>
 Initializes a new instance of the MediaTypeBuilder class.
* `MediaTypeBuilder(java.lang.String type,
                java.lang.String subtype)`<br>
 Initializes a new instance of the MediaTypeBuilder class.
* `java.lang.String getSubType()`<br>
 Gets this value's subtype.
* `java.lang.String getTopLevelType()`<br>
 Gets this value's top-level type.
* `boolean isMultipart()`<br>
 Gets a value indicating whether this is a multipart media type.
* `boolean isText()`<br>
 Gets a value indicating whether this is a text media type.
* `MediaTypeBuilder RemoveParameter(java.lang.String name)`<br>
 Removes a parameter from this builder object.
* `MediaTypeBuilder SetParameter(java.lang.String name,
            java.lang.String value)`<br>
 Not documented yet.
* `void setSubType(java.lang.String value)`<br>
* `MediaTypeBuilder SetSubType(java.lang.String str)`<br>
 Not documented yet.
* `void setTopLevelType(java.lang.String value)`<br>
* `MediaTypeBuilder SetTopLevelType(java.lang.String str)`<br>
 Sets this media type's top-level type.
* `MediaType ToMediaType()`<br>
 Converts this builder to an immutable media type object.
* `java.lang.String toString()`<br>
 Converts this object to a text string.

## Constructors

* `MediaTypeBuilder()`<br>
 Initializes a new instance of the MediaTypeBuilder class.
* `MediaTypeBuilder(MediaType mt)`<br>
 Initializes a new instance of the MediaTypeBuilder class.
* `MediaTypeBuilder(java.lang.String type,
                java.lang.String subtype)`<br>
 Initializes a new instance of the MediaTypeBuilder class.

## Method Details

### MediaTypeBuilder
    public MediaTypeBuilder()
Initializes a new instance of the MediaTypeBuilder class.
### MediaTypeBuilder
    public MediaTypeBuilder(MediaType mt)
Initializes a new instance of the MediaTypeBuilder class.

**Parameters:**

* <code>mt</code> - A MediaType object.

**Throws:**

* <code>java.lang.NullPointerException</code> - The parameter <code>mt</code> is null.

### MediaTypeBuilder
    public MediaTypeBuilder(java.lang.String type, java.lang.String subtype)
Initializes a new instance of the MediaTypeBuilder class.

**Parameters:**

* <code>type</code> - A string object.

* <code>subtype</code> - Another string object.

### getTopLevelType
    public final java.lang.String getTopLevelType()
Gets this value's top-level type.

**Returns:**

* This value's top-level type.

### setTopLevelType
    public final void setTopLevelType(java.lang.String value)
### getSubType
    public final java.lang.String getSubType()
Gets this value's subtype.

**Returns:**

* This value's subtype.

### setSubType
    public final void setSubType(java.lang.String value)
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

### ToMediaType
    public MediaType ToMediaType()
Converts this builder to an immutable media type object.

**Returns:**

* A MediaType object.

### SetTopLevelType
    public MediaTypeBuilder SetTopLevelType(java.lang.String str)
Sets this media type's top-level type.

**Parameters:**

* <code>str</code> - A string object naming a top-level type, such as "text" or
 "audio".

**Returns:**

* This instance.

**Throws:**

* <code>java.lang.NullPointerException</code> - The parameter <code>str</code> is null.

* <code>java.lang.IllegalArgumentException</code> - The parameter <code>str</code> is syntactically invalid
 for a top-level type.

### RemoveParameter
    public MediaTypeBuilder RemoveParameter(java.lang.String name)
Removes a parameter from this builder object.

**Parameters:**

* <code>name</code> - Name of the parameter to remove. The name is compared
 case-insensitively.

**Returns:**

* This instance.

**Throws:**

* <code>java.lang.NullPointerException</code> - The parameter <code>name</code> is null.

### SetParameter
    public MediaTypeBuilder SetParameter(java.lang.String name, java.lang.String value)
Not documented yet.

**Parameters:**

* <code>name</code> - Name of the parameter to set. The name is compared
 case-insensitively.

* <code>value</code> - A string object.

**Returns:**

* This instance.

**Throws:**

* <code>java.lang.NullPointerException</code> - The parameter <code>value</code> or <code>name</code> is
 null.

### SetSubType
    public MediaTypeBuilder SetSubType(java.lang.String str)
Not documented yet.

**Parameters:**

* <code>str</code> - A string object.

**Returns:**

* This instance.

**Throws:**

* <code>java.lang.NullPointerException</code> - The parameter <code>str</code> is null.

### toString
    public java.lang.String toString()
Converts this object to a text string.

**Overrides:**

* <code>toString</code>&nbsp;in class&nbsp;<code>java.lang.Object</code>

**Returns:**

* A string representation of this object.
