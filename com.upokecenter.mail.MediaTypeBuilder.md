# com.upokecenter.mail.MediaTypeBuilder

    public final class MediaTypeBuilder extends Object

A mutable media type object.
## Methods

* `MediaTypeBuilder()`<br>
* `MediaTypeBuilder(MediaType mt)`<br>
* `MediaTypeBuilder(String type,
                String subtype)`<br>
* `String getSubType()`<br>
  Gets this value's subtype.
* `String getTopLevelType()`<br>
  Gets this value's top-level type.
* `boolean isMultipart()`<br>
  Gets a value indicating whether this is a multipart media type.
* `boolean isText()`<br>
  Gets a value indicating whether this is a text media type.
* `MediaTypeBuilder RemoveParameter(String name)`<br>
  Not documented yet.
* `MediaTypeBuilder SetParameter(String name,
            String value)`<br>
  Not documented yet.
* `void setSubType(String value)`<br>
* `MediaTypeBuilder SetSubType(String str)`<br>
  Not documented yet.
* `void setTopLevelType(String value)`<br>
* `MediaTypeBuilder SetTopLevelType(String str)`<br>
  Not documented yet.
* `MediaType ToMediaType()`<br>
  Not documented yet.
* `String toString()`<br>
  Converts this object to a text string.

## Constructors

* `MediaTypeBuilder()`<br>
* `MediaTypeBuilder(MediaType mt)`<br>
* `MediaTypeBuilder(String type,
                String subtype)`<br>

## Method Details

### getTopLevelType
    public String getTopLevelType()
Gets this value's top-level type.

**Returns:**

* This value's top-level type.

### setTopLevelType
    public void setTopLevelType(String value)
### getSubType
    public String getSubType()
Gets this value's subtype.

**Returns:**

* This value's subtype.

### setSubType
    public void setSubType(String value)
### isText
    public boolean isText()
Gets a value indicating whether this is a text media type.

**Returns:**

* True if this is a text media type; otherwise, false..

### isMultipart
    public boolean isMultipart()
Gets a value indicating whether this is a multipart media type.

**Returns:**

* True if this is a multipart media type; otherwise, false..

### ToMediaType
    public MediaType ToMediaType()
Not documented yet.

**Returns:**

* A MediaType object.

### SetTopLevelType
    public MediaTypeBuilder SetTopLevelType(String str)
Not documented yet.

**Parameters:**

* <code>str</code> - A string object.


**Returns:**

* This instance.

### RemoveParameter
    public MediaTypeBuilder RemoveParameter(String name)
Not documented yet.

**Parameters:**

* <code>name</code> - A string object.


**Returns:**

* This instance.

### SetParameter
    public MediaTypeBuilder SetParameter(String name,
                            String value)
Not documented yet.

**Parameters:**

* <code>name</code> - A string object.

* <code>value</code> - A string object. (2).


**Returns:**

* This instance.

### SetSubType
    public MediaTypeBuilder SetSubType(String str)
Not documented yet.

**Parameters:**

* <code>str</code> - A string object.


**Returns:**

* This instance.

### toString
    public String toString()
Converts this object to a text string.

**Overrides:**

* <code>toString</code>&nbsp;in class&nbsp;<code>Object</code>


**Returns:**

* A string representation of this object.

