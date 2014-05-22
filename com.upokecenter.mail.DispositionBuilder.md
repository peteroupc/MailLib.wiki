# com.upokecenter.mail.DispositionBuilder

    public class DispositionBuilder extends java.lang.Object

Description of DispositionBuilder.
## Methods

* `DispositionBuilder()`<br>
* `DispositionBuilder(ContentDisposition mt)`<br>
* `DispositionBuilder(java.lang.String type)`<br>
* `java.lang.String getDispositionType()`<br>
  Gets a value not documented yet.
* `boolean isMultipart()`<br>
  Gets a value indicating whether this is a multipart media type.
* `boolean isText()`<br>
  Gets a value indicating whether this is a text media type.
* `DispositionBuilder RemoveParameter(java.lang.String name)`<br>
  Not documented yet.
* `void setDispositionType(java.lang.String value)`<br>
* `DispositionBuilder SetDispositionType(java.lang.String str)`<br>
  Not documented yet.
* `DispositionBuilder SetParameter(java.lang.String name,
            java.lang.String value)`<br>
  Not documented yet.
* `ContentDisposition ToDisposition()`<br>
  Not documented yet.
* `java.lang.String toString()`<br>
  Converts this object to a text string.

## Constructors

* `DispositionBuilder()`<br>
* `DispositionBuilder(ContentDisposition mt)`<br>
* `DispositionBuilder(java.lang.String type)`<br>

## Method Details

### getDispositionType
    public java.lang.String getDispositionType()
Gets a value not documented yet.

**Returns:**

* A value not documented yet.

### setDispositionType
    public void setDispositionType(java.lang.String value)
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

### ToDisposition
    public ContentDisposition ToDisposition()
Not documented yet.

**Returns:**

* A MediaType object.

### SetDispositionType
    public DispositionBuilder SetDispositionType(java.lang.String str)
Not documented yet.

**Parameters:**

* <code>str</code> - A string object.


**Returns:**

* This instance.

### RemoveParameter
    public DispositionBuilder RemoveParameter(java.lang.String name)
Not documented yet.

**Parameters:**

* <code>name</code> - A string object.


**Returns:**

* This instance.

### SetParameter
    public DispositionBuilder SetParameter(java.lang.String name,
                              java.lang.String value)
Not documented yet.

**Parameters:**

* <code>name</code> - A string object.

* <code>value</code> - A string object. (2).


**Returns:**

* This instance.

### toString
    public java.lang.String toString()
Converts this object to a text string.

**Overrides:**

* <code>toString</code>&nbsp;in class&nbsp;<code>java.lang.Object</code>


**Returns:**

* A string representation of this object.

