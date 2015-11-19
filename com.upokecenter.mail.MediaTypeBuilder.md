# com.upokecenter.mail.MediaTypeBuilder

    public final class MediaTypeBuilder extends Object

A mutable media type object.
## Methods

* `MediaTypeBuilder()`<br>
 Initializes a new instance of the MediaTypeBuilder class.
* `MediaTypeBuilder(MediaType mt)`<br>
 Initializes a new instance of the MediaTypeBuilder class.
* `MediaTypeBuilder(String type,
                String subtype)`<br>
 Initializes a new instance of the MediaTypeBuilder class.
* `String getSubType()`<br>
 Gets this value's subtype.
* `String getTopLevelType()`<br>
 Gets this value's top-level type.
* `boolean isMultipart()`<br>
 Gets a value indicating whether this is a multipart media type.
* `boolean isText()`<br>
 Gets a value indicating whether this is a text media type.
* `MediaTypeBuilder RemoveParameter(String name)`<br>
 Removes a parameter from this builder object.
* `MediaTypeBuilder SetParameter(String name,
            String value)`<br>
 Not documented yet.
* `void setSubType(String value)`<br>
* `MediaTypeBuilder SetSubType(String str)`<br>
 Not documented yet.
* `void setTopLevelType(String value)`<br>
* `MediaTypeBuilder SetTopLevelType(String str)`<br>
 Sets this media type's top-level type.
* `MediaType ToMediaType()`<br>
 Converts this builder to an immutable media type object.
* `String toString()`<br>
 Converts this object to a text string.

## Constructors

* `MediaTypeBuilder()`<br>
 Initializes a new instance of the MediaTypeBuilder class.
* `MediaTypeBuilder(MediaType mt)`<br>
 Initializes a new instance of the MediaTypeBuilder class.
* `MediaTypeBuilder(String type,
                String subtype)`<br>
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

* <code>NullPointerException</code> - The parameter <code>mt</code> is null.

### MediaTypeBuilder
    public MediaTypeBuilder(String type, String subtype)
Initializes a new instance of the MediaTypeBuilder class.

**Parameters:**

* <code>type</code> - A string object.

* <code>subtype</code> - Another string object.

### getTopLevelType
    public final String getTopLevelType()
Gets this value's top-level type.

**Returns:**

* This value's top-level type.

### setTopLevelType
    public final void setTopLevelType(String value)
### getSubType
    public final String getSubType()
Gets this value's subtype.

**Returns:**

* This value's subtype.

### setSubType
    public final void setSubType(String value)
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
    public MediaTypeBuilder SetTopLevelType(String str)
Sets this media type's top-level type.

**Parameters:**

* <code>str</code> - A string object naming a top-level type, such as "text" or
 "audio".

**Returns:**

* This instance.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>str</code> is null.

* <code>IllegalArgumentException</code> - The parameter <code>str</code> is syntactically invalid
 for a top-level type.

### RemoveParameter
    public MediaTypeBuilder RemoveParameter(String name)
Removes a parameter from this builder object.

**Parameters:**

* <code>name</code> - Name of the parameter to remove. The name is compared
 case-insensitively.

**Returns:**

* This instance.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>name</code> is null.

### SetParameter
    public MediaTypeBuilder SetParameter(String name, String value)
Not documented yet.

**Parameters:**

* <code>name</code> - Name of the parameter to set. The name is compared
 case-insensitively.

* <code>value</code> - A string object.

**Returns:**

* This instance.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>value</code> or <code>name</code> is
 null.

### SetSubType
    public MediaTypeBuilder SetSubType(String str)
Not documented yet.

**Parameters:**

* <code>str</code> - A string object.

**Returns:**

* This instance.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>str</code> is null.

### toString
    public String toString()
Converts this object to a text string.

**Overrides:**

* <code>toString</code>&nbsp;in class&nbsp;<code>Object</code>

**Returns:**

* A string representation of this object.
