# com.upokecenter.mail.MediaTypeBuilder

    public final class MediaTypeBuilder extends java.lang.Object

A mutable media type object.
## Methods

* `MediaTypeBuilder()`<br>
* `MediaTypeBuilder(MediaType mt)`<br>
* `MediaTypeBuilder(java.lang.String type,
                java.lang.String subtype)`<br>
* `java.lang.String getSubType()`<br>
  Gets this value's subtype.
* `java.lang.String getTopLevelType()`<br>
  Gets this value's top-level type.
* `boolean isMultipart()`<br>
  Gets a value indicating whether this is a multipart media type.
* `boolean isText()`<br>
  Gets a value indicating whether this is a text media type.
* `MediaTypeBuilder RemoveParameter(java.lang.String name)`<br>
  Not documented yet.
* `MediaTypeBuilder SetParameter(java.lang.String name,
            java.lang.String value)`<br>
  Not documented yet.
* `void setSubType(java.lang.String value)`<br>
* `MediaTypeBuilder SetSubType(java.lang.String str)`<br>
  Not documented yet.
* `void setTopLevelType(java.lang.String value)`<br>
* `MediaTypeBuilder SetTopLevelType(java.lang.String str)`<br>
  Not documented yet.
* `MediaType ToMediaType()`<br>
  Not documented yet.
* `java.lang.String toString()`<br>
  Converts this object to a text string.

## Constructors

* `MediaTypeBuilder()`<br>
* `MediaTypeBuilder(MediaType mt)`<br>
* `MediaTypeBuilder(java.lang.String type,
                java.lang.String subtype)`<br>

## Method Details

### getTopLevelType
    public java.lang.String getTopLevelType()
Gets this value's top-level type.

**Returns:**

* This value's top-level type.

### setTopLevelType
    public void setTopLevelType(java.lang.String value)
### getSubType
    public java.lang.String getSubType()
Gets this value's subtype.

**Returns:**

* This value's subtype.

### setSubType
    public void setSubType(java.lang.String value)
### isText
    public boolean isText()
Gets a value indicating whether this is a text media type.

**Returns:**

* Whether this is a text media type.

### isMultipart
    public boolean isMultipart()
Gets a value indicating whether this is a multipart media type.

**Returns:**

* Whether this is a multipart media type.

### ToMediaType
    public MediaType ToMediaType()
Not documented yet.

**Returns:**

* A MediaType object.

### SetTopLevelType
    public MediaTypeBuilder SetTopLevelType(java.lang.String str)
Not documented yet.

**Parameters:**

* <code>str</code> - A string object.


**Returns:**

* This instance.

### RemoveParameter
    public MediaTypeBuilder RemoveParameter(java.lang.String name)
Not documented yet.

**Parameters:**

* <code>name</code> - A string object.


**Returns:**

* This instance.

### SetParameter
    public MediaTypeBuilder SetParameter(java.lang.String name,
                            java.lang.String value)
Not documented yet.

**Parameters:**

* <code>name</code> - A string object.

* <code>value</code> - A string object. (2).


**Returns:**

* This instance.

### SetSubType
    public MediaTypeBuilder SetSubType(java.lang.String str)
Not documented yet.

**Parameters:**

* <code>str</code> - A string object.


**Returns:**

* This instance.

### toString
    public java.lang.String toString()
Converts this object to a text string.

**Overrides:**

* <code>toString</code>&nbsp;in class&nbsp;<code>java.lang.Object</code>


**Returns:**

* A string representation of this object.

