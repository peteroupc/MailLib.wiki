# com.upokecenter.mail.ContentDisposition

    public class ContentDisposition extends Object

Description of ContentDisposition.
## Fields

* `static ContentDisposition Attachment`<br>
* `static ContentDisposition Inline`<br>

## Methods

* `boolean equals(Object obj)`<br>
* `String getDispositionType()`<br>
  Gets a value not documented yet.
* `String GetParameter(String name)`<br>
  Not documented yet.
* `Map<String,String> getParameters()`<br>
  Gets a value not documented yet.
* `int hashCode()`<br>
  Returns the hash code for this instance.
* `boolean isAttachment()`<br>
  Gets a value indicating whether the disposition type is attachment.
* `boolean isInline()`<br>
  Gets a value indicating whether the disposition type is inline.
* `static ContentDisposition Parse(String dispoValue)`<br>
  Parses a media type string and returns a media type object.
* `static ContentDisposition Parse(String str,
     ContentDisposition defaultValue)`<br>
  Not documented yet.
* `String toString()`<br>
  Converts this object to a text string.

## Field Details

### Attachment
    public static final ContentDisposition Attachment
### Inline
    public static final ContentDisposition Inline
## Method Details

### getDispositionType
    public String getDispositionType()
Gets a value not documented yet.

**Returns:**

* A value not documented yet.

### equals
    public boolean equals(Object obj)

**Overrides:**

* <code>equals</code>&nbsp;in class&nbsp;<code>Object</code>

### hashCode
    public int hashCode()
Returns the hash code for this instance.

**Overrides:**

* <code>hashCode</code>&nbsp;in class&nbsp;<code>Object</code>


**Returns:**

* A 32-bit hash code.

### isInline
    public boolean isInline()
Gets a value indicating whether the disposition type is inline.

**Returns:**

* Whether the disposition type is inline.

### isAttachment
    public boolean isAttachment()
Gets a value indicating whether the disposition type is attachment.

**Returns:**

* Whether the disposition type is attachment.

### getParameters
    public Map<String,String> getParameters()
Gets a value not documented yet.

**Returns:**

* A value not documented yet.

### toString
    public String toString()
Converts this object to a text string.

**Overrides:**

* <code>toString</code>&nbsp;in class&nbsp;<code>Object</code>


**Returns:**

* A string representation of this object.

### GetParameter
    public String GetParameter(String name)
Not documented yet.

**Parameters:**

* <code>name</code> - A string object. (2).


**Returns:**

* A string object.

### Parse
    public static ContentDisposition Parse(String dispoValue)
Parses a media type string and returns a media type object.

**Parameters:**

* <code>dispoValue</code> - A string object.


**Returns:**

* A media type object, or "Attachment" if <code>dispoValue</code>
 is empty or syntactically invalid.

### Parse
    public static ContentDisposition Parse(String str,
                       ContentDisposition defaultValue)
Not documented yet.

**Parameters:**

* <code>str</code> - A string object.

* <code>defaultValue</code> - Can be null.


**Returns:**

* A ContentDisposition object.

