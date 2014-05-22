# com.upokecenter.mail.MediaType

    public final class MediaType extends java.lang.Object

Specifies what kind of data a message body is.
## Fields

* `static MediaType MessageRfc822`<br>
* `static MediaType TextPlainAscii`<br>
* `static MediaType TextPlainUtf8`<br>

## Methods

* `boolean equals(java.lang.Object obj)`<br>
* `java.lang.String GetCharset() "us-ascii"`<br>
  Returns the charset parameter, converted to ASCII lower-case, if
 it exists, or "us-ascii" if the media type is ill-formed
 (RFC2045 sec.
* `java.lang.String GetParameter(java.lang.String name)`<br>
  Not documented yet.
* `java.util.Map<java.lang.String,java.lang.String> getParameters()`<br>
  Gets a value not documented yet.
* `java.lang.String getSubType()`<br>
  Gets this media type's subtype.
* `java.lang.String getTopLevelType()`<br>
  Gets a value not documented yet.
* `java.lang.String getTypeAndSubType()`<br>
  Gets a value not documented yet.
* `int hashCode()`<br>
  Returns the hash code for this instance.
* `boolean isMultipart()`<br>
  Gets a value indicating whether this is a multipart media type.
* `boolean isText()`<br>
  Gets a value indicating whether this is a text media type.
* `static MediaType Parse(java.lang.String mediaTypeValue)`<br>
  Parses a media type string and returns a media type object.
* `static MediaType Parse(java.lang.String str,
     MediaType defaultValue)`<br>
  Not documented yet.
* `java.lang.String toString()`<br>
  Converts this object to a text string.

## Field Details

### TextPlainAscii
    public static final MediaType TextPlainAscii
### TextPlainUtf8
    public static final MediaType TextPlainUtf8
### MessageRfc822
    public static final MediaType MessageRfc822
## Method Details

### getTopLevelType
    public java.lang.String getTopLevelType()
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

### getSubType
    public java.lang.String getSubType()
Gets this media type's subtype.

**Returns:**

* This media type's subtype.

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

### GetCharset
    public java.lang.String GetCharset()
Returns the charset parameter, converted to ASCII lower-case, if
 it exists, or <code>"us-ascii"</code> if the media type is ill-formed
 (RFC2045 sec. 5.2), or if the media type is "text/plain" and doesn't
 have a charset parameter (see RFC2046 and RFC3023, respectively),
 or the default charset, if any, for the media type if the charset parameter
 is absent. Returns an empty string in all other cases.

**Returns:**

* A string object.

### GetParameter
    public java.lang.String GetParameter(java.lang.String name)
Not documented yet.

**Parameters:**

* <code>name</code> - A string object. (2).


**Returns:**

* A string object.

### getTypeAndSubType
    public java.lang.String getTypeAndSubType()
Gets a value not documented yet.

**Returns:**

* A value not documented yet.

### Parse
    public static MediaType Parse(java.lang.String mediaTypeValue)
Parses a media type string and returns a media type object.

**Parameters:**

* <code>mediaTypeValue</code> - A string object.


**Returns:**

* A media type object, or text/plain if <code>mediaTypeValue</code>
 is empty or syntactically invalid.

### Parse
    public static MediaType Parse(java.lang.String str,
              MediaType defaultValue)
Not documented yet.

**Parameters:**

* <code>str</code> - A string object.

* <code>defaultValue</code> - Can be null.


**Returns:**

* A MediaType object.

