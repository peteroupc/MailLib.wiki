# com.upokecenter.mail.ContentDisposition

    public class ContentDisposition extends java.lang.Object

Description of ContentDisposition.
## Fields

* `static ContentDisposition Attachment`<br>
* `static ContentDisposition Inline`<br>

## Methods

* `boolean equals(java.lang.Object obj)`<br>
* `java.lang.String getDispositionType()`<br>
  Gets a value not documented yet.
* `java.lang.String GetParameter(java.lang.String name)`<br>
  Not documented yet.
* `java.util.Map<java.lang.String,java.lang.String> getParameters()`<br>
  Gets a value not documented yet.
* `int hashCode()`<br>
  Returns the hash code for this instance.
* `boolean isAttachment()`<br>
  Gets a value indicating whether the disposition type is attachment.
* `boolean isInline()`<br>
  Gets a value indicating whether the disposition type is inline.
* `static java.lang.String MakeFilename(java.lang.String str)`<br>
  Converts a filename from the Content-Disposition header to a suitable
 name for saving data to a file.
* `static ContentDisposition Parse(java.lang.String dispoValue)`<br>
  Parses a media type string and returns a media type object.
* `static ContentDisposition Parse(java.lang.String str,
     ContentDisposition defaultValue)`<br>
  Not documented yet.
* `java.lang.String toString()`<br>
  Converts this object to a text string.

## Field Details

### Attachment
    public static final ContentDisposition Attachment
### Inline
    public static final ContentDisposition Inline
## Method Details

### getDispositionType
    public java.lang.String getDispositionType()
Gets a value not documented yet.

**Returns:**

* A value not documented yet.

### equals
    public boolean equals(java.lang.Object obj)

**Overrides:**

* <code>equals</code>&nbsp;in class&nbsp;<code>java.lang.Object</code>

### hashCode
    public int hashCode()
Returns the hash code for this instance.

**Overrides:**

* <code>hashCode</code>&nbsp;in class&nbsp;<code>java.lang.Object</code>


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
    public java.util.Map<java.lang.String,java.lang.String> getParameters()
Gets a value not documented yet.

**Returns:**

* A value not documented yet.

### toString
    public java.lang.String toString()
Converts this object to a text string.

**Overrides:**

* <code>toString</code>&nbsp;in class&nbsp;<code>java.lang.Object</code>


**Returns:**

* A string representation of this object.

### MakeFilename
    public static java.lang.String MakeFilename(java.lang.String str)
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
    public java.lang.String GetParameter(java.lang.String name)
Not documented yet.

**Parameters:**

* <code>name</code> - A string object. (2).


**Returns:**

* A string object.

### Parse
    public static ContentDisposition Parse(java.lang.String dispoValue)
Parses a media type string and returns a media type object.

**Parameters:**

* <code>dispoValue</code> - A string object.


**Returns:**

* A media type object, or "Attachment" if <code>dispoValue</code>
 is empty or syntactically invalid.

### Parse
    public static ContentDisposition Parse(java.lang.String str,
                       ContentDisposition defaultValue)
Not documented yet.

**Parameters:**

* <code>str</code> - A string object.

* <code>defaultValue</code> - Can be null.


**Returns:**

* A ContentDisposition object.

