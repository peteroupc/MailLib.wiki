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
* `static String MakeFilename(String str)`<br>
  Converts a filename from the Content-Disposition header to a suitable
 name for saving data to a file.
* `static ContentDisposition Parse(String dispoValue)`<br>
  Parses a media type string and returns a media type object.
* `static ContentDisposition Parse(String dispositionValue,
     ContentDisposition defaultValue)`<br>
  Creates a new content disposition object from the value of a Content-Disposition
 header field.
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

* True if the disposition type is inline; otherwise, false..

### isAttachment
    public boolean isAttachment()
Gets a value indicating whether the disposition type is attachment.

**Returns:**

* True if the disposition type is attachment; otherwise, false..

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

### MakeFilename
    public static String MakeFilename(String str)
Converts a filename from the Content-Disposition header to a suitable
 name for saving data to a file.

**Parameters:**

* <code>str</code> - A string representing a file name.


**Returns:**

* A string with the converted version of the file name. Among
 other things, encoded words under RFC 2047 are decoded (since they
 occur so frequently in Content-Disposition filenames); the value
 is decoded under RFC 2231 if possible; characters unsuitable for
 use in a filename (including the directory separators slash and backslash)
 are replaced with underscores; and the filename is truncated if it
 would otherwise be too long.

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
    public static ContentDisposition Parse(String dispositionValue,
                       ContentDisposition defaultValue)
Creates a new content disposition object from the value of a Content-Disposition
 header field.

**Parameters:**

* <code>dispositionValue</code> - A string object that should be the value
 of a Content-Disposition header field.

* <code>defaultValue</code> - The value to return in case the disposition value
 is syntactically invalid. Can be null.


**Returns:**

* A ContentDisposition object.

