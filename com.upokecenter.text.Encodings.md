# com.upokecenter.text.Encodings

    public final class Encodings extends Object

Not documented yet.
## Fields

* `static ICharacterEncoding UTF8`<br>
 Character encoding object for the UTF-8 character encoding.

## Methods

* `static String DecodeToString(ICharacterEncoding encoding,
              ITransform transform)`<br>
 Reads bytes from a data source and converts the bytes to a text string in a
 given encoding.
* `static ICharacterInput GetDecoderInput(ICharacterEncoding encoding,
               ITransform stream)`<br>
 Converts a character encoding into a character input stream.
* `static ICharacterEncoding GetEncoding(String name)`<br>
 Not documented yet.
* `static ICharacterEncoding GetEncoding(String name,
           boolean forEmail)`<br>
 Returns a character encoding from the given name.
* `static String ResolveAlias(String name)`<br>
* `static String ResolveAliasForEmail(String name)`<br>
 Resolves a character encoding's name to a canonical form, using rules more
 suitable for email.

## Field Details

### UTF8
    public static final ICharacterEncoding UTF8
Character encoding object for the UTF-8 character encoding.
## Method Details

### ResolveAlias
    public static String ResolveAlias(String name)
### ResolveAliasForEmail
    public static String ResolveAliasForEmail(String name)
Resolves a character encoding's name to a canonical form, using rules more
 suitable for email.

**Parameters:**

* <code>name</code> - A string naming a character encoding. Uses a modified version of
 the rules in the Encoding Standard to better conform, in some cases,
 to email standards like MIME, and some additional encodings may be
 supported. For instance, setting this value to true will enable the
 &#x22;utf-7&#x22; encoding and change. <code>"us-ascii"</code> and
 &#x22;iso-8859-1&#x22; to a 7 bit encoding and the 8-bit Latin-1
 encoding, respectively, rather than aliases to
 &#x22;windows-1252&#x22;, as specified in the Encoding Standard.

**Returns:**

* A standardized name for the encoding. Returns the empty string if
 <code>name</code> is null or empty, or if the encoding name is
 unsupported.

### DecodeToString
    public static String DecodeToString(ICharacterEncoding encoding, ITransform transform)
Reads bytes from a data source and converts the bytes to a text string in a
 given encoding. <p>In the .NET implementation, this method is
 implemented as an extension method to any object implementing
 ICharacterEncoding and can be called as follows:
 "encoding.DecodeString(transform)". If the object's class already has
 a DecodeString method with the same parameters, that method takes
 precedence over this extension method.</p>

**Parameters:**

* <code>encoding</code> - An object that implements a given character encoding. Any
 bytes that can&#x27;t be decoded are converted to the replacement
 character (U + FFFD).

* <code>transform</code> - An object that implements a byte stream.

**Returns:**

* The converted string.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>encoding</code> or <code>transform</code> is null.

### GetDecoderInput
    public static ICharacterInput GetDecoderInput(ICharacterEncoding encoding, ITransform stream)
Converts a character encoding into a character input stream. <p>In the .NET
 implementation, this method is implemented as an extension method to
 any object implementing ICharacterEncoding and can be called as
 follows: "encoding.GetDecoderInput(transform)". If the object's class
 already has a GetDecoderInput method with the same parameters, that
 method takes precedence over this extension method.</p>

**Parameters:**

* <code>encoding</code> - Encoding that exposes a decoder to be converted into a
 character input stream. If the decoder returns -2 (indicating a
 decode error), the character input stream handles the error by
 returning a replacement character in its place.

* <code>stream</code> - Byte stream to convert into Unicode characters.

**Returns:**

* An ICharacterInput object.

### GetEncoding
    public static ICharacterEncoding GetEncoding(String name)
Not documented yet.

**Parameters:**

* <code>name</code> - A string naming a character encoding.

**Returns:**

* An ICharacterEncoding object.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>name</code> is null.

### GetEncoding
    public static ICharacterEncoding GetEncoding(String name, boolean forEmail)
Returns a character encoding from the given name.

**Parameters:**

* <code>name</code> - A string naming a character encoding. See the ResolveAlias
 method.

* <code>forEmail</code> - If false, uses the encoding resolution rules in the Encoding
 Standard. If true, uses modified rules as described in the
 ResolveAliasForEmail method.

**Returns:**

* An object that enables encoding and decoding text in the given
 character encoding.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>name</code> is null.
