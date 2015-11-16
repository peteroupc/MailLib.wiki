# com.upokecenter.text.Encodings

    public final class Encodings extends Object

Contains methods for converting text from one character encoding to another.
 This class also contains convenience methods for converting strings
 and other character inputs to bytes.<p> A character encoding is a
 mapping from characters to a sequence of bytes.</p>
## Fields

* `static ICharacterEncoding UTF8`<br>
 Character encoding object for the UTF-8 character encoding.

## Methods

* `static String DecodeToString(ICharacterEncoding encoding,
              ITransform transform)`<br>
 Reads bytes from a data source and converts the bytes from a given encoding
 to a text string.
* `static byte[] EncodeToBytes(ICharacterInput input,
             ICharacterEncoder encoder)`<br>
 Reads Unicode characters from a character input and writes them to a byte
 array encoded in a given character encoding.
* `static byte[] EncodeToBytes(ICharacterInput input,
             ICharacterEncoding encoding)`<br>
 Reads Unicode characters from a character input and writes them to a byte
 array encoded using the given character encoder.
* `static ICharacterInput GetDecoderInput(ICharacterEncoding encoding,
               ITransform stream)`<br>
 Converts a character encoding into a character input stream, given a
 streamable source of bytes.
* `static ICharacterEncoding GetEncoding(String name)`<br>
 Returns a character encoding from the given name.
* `static ICharacterEncoding GetEncoding(String name,
           boolean forEmail)`<br>
 Returns a character encoding from the given name.
* `static String InputToString(ICharacterInput reader)`<br>
 Reads Unicode characters from a character input and converts them to a text
 string.
* `static String ResolveAlias(String name)`<br>
 Resolves a character encoding's name to a standard form.
* `static String ResolveAliasForEmail(String name)`<br>
 Resolves a character encoding's name to a canonical form, using rules more
 suitable for email.
* `static byte[] StringToBytes(ICharacterEncoder encoder,
             String str)`<br>
 Converts a text string to a byte array using the given character encoder.
* `static byte[] StringToBytes(ICharacterEncoding encoding,
             String str)`<br>
 Converts a text string to a byte array encoded in a given character
 encoding.

## Field Details

### UTF8
    public static final ICharacterEncoding UTF8
Character encoding object for the UTF-8 character encoding.
## Method Details

### ResolveAlias
    public static String ResolveAlias(String name)
Resolves a character encoding's name to a standard form.

**Parameters:**

* <code>name</code> - A string that names a given character encoding. Any leading and
 trailing whitespace is removed and the name converted to lowercase
 before resolving the encoding's name. The Encoding Standard supports
 only the following encodings (and defines aliases for most of
 them):<ul> <li><code>utf-8</code> - UTF-8 (the encoding recommended by the
 Encoding Standard for new data formats)</li> <li><code>utf-16le</code> -
 UTF-16 little-endian</li> <li><code>utf-16be</code> - UTF-16
 big-endian</li> <li>Two special purpose encodings
 (<code>x-user-defined</code> and <code>replacement</code>)</li> <li>28 legacy
 single-byte encodings (other than <code>x-user-defined</code>)</li>
 <li>Three legacy Japanese encodings (<code>shift_jis</code> and
 <code>euc-jp</code> and <code>iso-2022-jp</code>)</li> <li>Two legacy simplified
 Chinese encodings (<code>gbk</code> and <code>gb18030</code>)</li>
 <li><code>big5</code> - legacy traditional Chinese encoding</li>
 <li><code>euc-kr</code> - legacy Korean encoding</li> </ul>

**Returns:**

* A standardized name for the encoding. Returns the empty string if
 "name" is null or empty, or if the encoding name is unsupported.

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
Reads bytes from a data source and converts the bytes from a given encoding
 to a text string. <p>In the .NET implementation, this method is
 implemented as an extension method to any object implementing
 ICharacterEncoding and can be called as follows:
 "encoding.DecodeString(transform)". If the object's class already has
 a DecodeToString method with the same parameters, that method takes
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

### StringToBytes
    public static byte[] StringToBytes(ICharacterEncoding encoding, String str)
Converts a text string to a byte array encoded in a given character
 encoding. When reading the string, any unpaired surrogate
 characters are replaced with the replacement character (U +
 FFFD), and when writing to the byte array, any characters that
 can't be encoded are replaced with the byte 0x3f (the question
 mark character).
### EncodeToBytes
    public static byte[] EncodeToBytes(ICharacterInput input, ICharacterEncoding encoding)
Reads Unicode characters from a character input and writes them to a byte
 array encoded using the given character encoder. When writing to the
 byte array, any characters that can't be encoded are replaced with
 the byte 0x3f (the question mark character).
### EncodeToBytes
    public static byte[] EncodeToBytes(ICharacterInput input, ICharacterEncoder encoder)
Reads Unicode characters from a character input and writes them to a byte
 array encoded in a given character encoding. When writing to the byte
 array, any characters that can't be encoded are replaced with the
 byte 0x3f (the question mark character).
### StringToBytes
    public static byte[] StringToBytes(ICharacterEncoder encoder, String str)
Converts a text string to a byte array using the given character encoder.
 When reading the string, any unpaired surrogate characters are
 replaced with the replacement character (U + FFFD), and when writing
 to the byte array, any characters that can't be encoded are replaced
 with the byte 0x3f (the question mark character).
### InputToString
    public static String InputToString(ICharacterInput reader)
Reads Unicode characters from a character input and converts them to a text
 string.
### GetDecoderInput
    public static ICharacterInput GetDecoderInput(ICharacterEncoding encoding, ITransform stream)
Converts a character encoding into a character input stream, given a
 streamable source of bytes.<p>In the .NET implementation, this method
 is implemented as an extension method to any object implementing
 ICharacterEncoding and can be called as follows:
 "encoding.GetDecoderInput(transform)". If the object's class already
 has a GetDecoderInput method with the same parameters, that method
 takes precedence over this extension method.</p>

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
Returns a character encoding from the given name.

**Parameters:**

* <code>name</code> - A string naming a character encoding. See the ResolveAlias
 method.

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
