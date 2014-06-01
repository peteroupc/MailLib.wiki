# com.upokecenter.mail.DispositionBuilder

    public class DispositionBuilder extends Object

Description of DispositionBuilder.
## Methods

* `DispositionBuilder()`<br>
* `DispositionBuilder(ContentDisposition mt)`<br>
* `DispositionBuilder(String type)`<br>
* `String getDispositionType()`<br>
  Gets a value not documented yet.
* `boolean isMultipart()`<br>
  Gets a value indicating whether this is a multipart media type.
* `boolean isText()`<br>
  Gets a value indicating whether this is a text media type.
* `DispositionBuilder RemoveParameter(String name)`<br>
  Removes a parameter from this content disposition.
* `void setDispositionType(String value)`<br>
* `DispositionBuilder SetDispositionType(String str)`<br>
  Not documented yet.
* `DispositionBuilder SetParameter(String name,
            String value)`<br>
  Sets a parameter of this content disposition.
* `ContentDisposition ToDisposition()`<br>
  Converts this object to an immutable ContentDisposition object.
* `String toString()`<br>
  Converts this object to a text string.

## Constructors

* `DispositionBuilder()`<br>
* `DispositionBuilder(ContentDisposition mt)`<br>
* `DispositionBuilder(String type)`<br>

## Method Details

### getDispositionType
    public String getDispositionType()
Gets a value not documented yet.

**Returns:**

* A value not documented yet.

### setDispositionType
    public void setDispositionType(String value)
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

### ToDisposition
    public ContentDisposition ToDisposition()
Converts this object to an immutable ContentDisposition object.

**Returns:**

* A MediaType object.

### SetDispositionType
    public DispositionBuilder SetDispositionType(String str)
Not documented yet.

**Parameters:**

* <code>str</code> - A string object.


**Returns:**

* This instance.

### RemoveParameter
    public DispositionBuilder RemoveParameter(String name)
Removes a parameter from this content disposition.

**Parameters:**

* <code>name</code> - The parameter to remove. The name is compared case insensitively.


**Returns:**

* This instance.

### SetParameter
    public DispositionBuilder SetParameter(String name,
                              String value)
Sets a parameter of this content disposition.

**Parameters:**

* <code>name</code> - Name of the parameter to set. If this name already exists
 (compared case-insensitively), it will be overwritten.

* <code>value</code> - Value of the parameter to set.


**Returns:**

* This instance.

### toString
    public String toString()
Converts this object to a text string.

**Overrides:**

* <code>toString</code>&nbsp;in class&nbsp;<code>Object</code>


**Returns:**

* A string representation of this object.

