# com.upokecenter.text.Encodings

    public final class Encodings extends Object

Contains methods for converting text from one character encoding to another.
 This class also contains convenience methods for converting strings
 and other character inputs to bytes. <p>A character encoding is a
 mapping from characters to a sequence of bytes.</p>
## Fields

* `static ICharacterEncoding UTF8`<br>
 Character encoding object for the UTF-8 character encoding.

## Methods

* `static String DecodeToString(ICharacterEncoding enc,
              byte[] bytes)`<br>
 Not documented yet.
* `static String DecodeToString(ICharacterEncoding enc,
              byte[] bytes,
              int offset,
              int length)`<br>
 Not documented yet.
* `static String DecodeToString(ICharacterEncoding encoding,
              IByteReader transform)`<br>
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
* `static byte[] EncodeToBytes(String str,
             ICharacterEncoding enc)`<br>
 Not documented yet.
* `static void EncodeToBytes(String str,
             ICharacterEncoding enc,
             IWriter writer)`<br>
 Not documented yet.
* `static void EncodeToWriter(ICharacterInput input,
              ICharacterEncoder encoder,
              IWriter writer)`<br>
 Reads Unicode characters from a character input and writes them to a byte
 array encoded in a given character encoding.
* `static void EncodeToWriter(ICharacterInput input,
              ICharacterEncoding encoding,
              IWriter writer)`<br>
 Reads Unicode characters from a character input and writes them to a byte
 array encoded using the given character encoder.
* `static ICharacterInput GetDecoderInput(ICharacterEncoding encoding,
               IByteReader stream)`<br>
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
* `static ICharacterInput StringToInput(String str,
             int offset,
             int length)`<br>
 Not documented yet.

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
 before resolving the encoding&#x27;s name. The Encoding Standard
 supports only the following encodings (and defines aliases for most
 of them):. <ul> <li><code>utf-8</code> - UTF-8 (8-bit universal character
 set, the encoding recommended by the Encoding Standard for new data
 formats)</li> <li><code>utf-16le</code> - UTF-16 little-endian (16-bit
 UCS)</li> <li><code>utf-16be</code> - UTF-16 big-endian (16-bit UCS)</li>
 <li>Two special purpose encodings: <code>x-user-defined</code> and
 <code>replacement</code></li> <li>28 legacy single-byte encodings: <ul>
 <li><code>windows-1252</code> - Western Europe</li> <li><code>iso-8859-2</code>,
 <code>windows-1250</code> - Central Europe</li> <li><code>iso-8859-10</code> -
 Northern Europe</li> <li><code>iso-8859-4</code>, <code>windows-1257</code> -
 Baltic</li> <li><code>iso-8859-13</code> - Estonian</li>
 <li><code>iso-8859-14</code> - Celtic</li> <li><code>iso-8859-16</code> -
 Romanian</li> <li><code>iso-8859-5</code>, <code>ibm866</code>, <code>koi8-r</code>,
 <code>windows-1251</code>, <code>x-mac-cyrillic</code> - Cyrillic</li>
 <li><code>koi8-u</code> - Ukrainian</li> <li><code>iso-8859-7</code>,
 <code>windows-1253</code> - Greek</li> <li><code>iso-8859-6</code>,
 <code>windows-1256</code> - Arabic</li> <li><code>iso-8859-8</code>,
 <code>iso-8859-8-i</code>, <code>windows-1255</code> - Hebrew</li>
 <li><code>iso-8859-3</code> - Latin 3</li> <li><code>iso-8859-15</code> - Latin
 9</li> <li><code>windows-1254</code> - Turkish</li> <li><code>windows-874</code>
 - Thai</li> <li><code>windows-1258</code> - Vietnamese</li>
 <li><code>macintosh</code> - Mac Roman</li></ul></li> <li>Three legacy
 Japanese encodings: <code>shift_jis</code>, <code>euc-jp</code>,
 <code>iso-2022-jp</code></li> <li>Two legacy simplified Chinese encodings:
 <code>gbk</code> and <code>gb18030</code></li> <li><code>big5</code> - legacy
 traditional Chinese encoding</li> <li><code>euc-kr</code> - legacy Korean
 encoding</li></ul>

**Returns:**

* A standardized name for the encoding. Returns the empty string if
 <code>name</code> is null or empty, or if the encoding name is
 unsupported.

### ResolveAliasForEmail
    public static String ResolveAliasForEmail(String name)
Resolves a character encoding's name to a canonical form, using rules more
 suitable for email.

**Parameters:**

* <code>name</code> - A string naming a character encoding. Uses a modified version of
 the rules in the Encoding Standard to better conform, in some cases,
 to email standards like MIME. In addition to the encodings mentioned
 in ResolveAlias, the following additional encodings are supported:.
 <ul> <li><code>us-ascii</code> - ASCII 7-bit encoding, rather than an alias
 to <code>windows-1252</code>, as specified in the Encoding Standard</li>
 <li><code>iso-8859-1</code> - Latin-1 8-bit encoding, rather than an alias
 to <code>windows-1252</code>, as specified in the Encoding Standard</li>
 <li><code>utf-7</code> - UTF-7 (7-bit universal character set)</li></ul>

**Returns:**

* A standardized name for the encoding. Returns the empty string if
 <code>name</code> is null or empty, or if the encoding name is
 unsupported.

### DecodeToString
    public static String DecodeToString(ICharacterEncoding encoding, IByteReader transform)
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
 encoding. When reading the string, any unpaired surrogate characters
 are replaced with the replacement character (U + FFFD), and when
 writing to the byte array, any characters that can't be encoded are
 replaced with the byte 0x3f (the question mark character). <p>In the
 .NET implementation, this method is implemented as an extension
 method to any object implementing ICharacterEncoding and can be
 called as follows: <code>encoding.StringToBytes(str)</code>. If the
 object's class already has a StringToBytes method with the same
 parameters, that method takes precedence over this extension
 method.</p>

**Parameters:**

* <code>encoding</code> - Not documented yet.

* <code>str</code> - Not documented yet.

**Returns:**

* A byte array.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>encoding</code> is null.

### EncodeToBytes
    public static byte[] EncodeToBytes(ICharacterInput input, ICharacterEncoding encoding)
Reads Unicode characters from a character input and writes them to a byte
 array encoded using the given character encoder. When writing to the
 byte array, any characters that can't be encoded are replaced with
 the byte 0x3f (the question mark character). <p>In the .NET
 implementation, this method is implemented as an extension method to
 any object implementing ICharacterInput and can be called as follows:
 <code>input.EncodeToBytes(encoding)</code>. If the object's class already
 has a EncodeToBytes method with the same parameters, that method
 takes precedence over this extension method.</p>

**Parameters:**

* <code>input</code> - Not documented yet.

* <code>encoding</code> - Not documented yet.

**Returns:**

* A byte array.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>encoding</code> is null.

### EncodeToBytes
    public static byte[] EncodeToBytes(ICharacterInput input, ICharacterEncoder encoder)
Reads Unicode characters from a character input and writes them to a byte
 array encoded in a given character encoding. When writing to the byte
 array, any characters that can't be encoded are replaced with the
 byte 0x3f (the question mark character). <p>In the .NET
 implementation, this method is implemented as an extension method to
 any object implementing ICharacterInput and can be called as follows:
 <code>input.EncodeToBytes(encoder)</code>. If the object's class already
 has a EncodeToBytes method with the same parameters, that method
 takes precedence over this extension method.</p>

**Parameters:**

* <code>input</code> - Not documented yet.

* <code>encoder</code> - Not documented yet.

**Returns:**

* A byte array.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>encoder</code> or <code>input</code>
 is null.

### EncodeToWriter
    public static void EncodeToWriter(ICharacterInput input, ICharacterEncoding encoding, IWriter writer)
Reads Unicode characters from a character input and writes them to a byte
 array encoded using the given character encoder. When writing to the
 byte array, any characters that can't be encoded are replaced with
 the byte 0x3f (the question mark character). <p>In the .NET
 implementation, this method is implemented as an extension method to
 any object implementing ICharacterInput and can be called as follows:
 <code>input.EncodeToBytes(encoding)</code>. If the object's class already
 has a EncodeToBytes method with the same parameters, that method
 takes precedence over this extension method.</p>

**Parameters:**

* <code>input</code> - Not documented yet.

* <code>encoding</code> - Not documented yet.

* <code>writer</code> - An IWriter object.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>encoding</code> is null.

### EncodeToWriter
    public static void EncodeToWriter(ICharacterInput input, ICharacterEncoder encoder, IWriter writer)
Reads Unicode characters from a character input and writes them to a byte
 array encoded in a given character encoding. When writing to the byte
 array, any characters that can't be encoded are replaced with the
 byte 0x3f (the question mark character). <p>In the .NET
 implementation, this method is implemented as an extension method to
 any object implementing ICharacterInput and can be called as follows:
 <code>input.EncodeToBytes(encoder)</code>. If the object's class already
 has a EncodeToBytes method with the same parameters, that method
 takes precedence over this extension method.</p>

**Parameters:**

* <code>input</code> - Not documented yet.

* <code>encoder</code> - Not documented yet.

* <code>writer</code> - An IWriter object.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>encoder</code> or <code>input</code>
 is null.

### StringToBytes
    public static byte[] StringToBytes(ICharacterEncoder encoder, String str)
Converts a text string to a byte array using the given character encoder.
 When reading the string, any unpaired surrogate characters are
 replaced with the replacement character (U + FFFD), and when writing
 to the byte array, any characters that can't be encoded are replaced
 with the byte 0x3f (the question mark character). <p>In the .NET
 implementation, this method is implemented as an extension method to
 any object implementing ICharacterEncoder and can be called as
 follows: <code>encoder.StringToBytes(str)</code>. If the object's class
 already has a StringToBytes method with the same parameters, that
 method takes precedence over this extension method.</p>

**Parameters:**

* <code>encoder</code> - Not documented yet.

* <code>str</code> - Not documented yet.

**Returns:**

* A byte array.

### DecodeToString
    public static String DecodeToString(ICharacterEncoding enc, byte[] bytes)
Not documented yet. <p>In the .NET implementation, this method is
 implemented as an extension method to any object implementing
 ICharacterEncoding and can be called as follows:
 <code>enc.DecodeToString(bytes)</code>. If the object's class already has a
 DecodeToString method with the same parameters, that method takes
 precedence over this extension method.</p>

**Parameters:**

* <code>enc</code> - An ICharacterEncoding object.

* <code>bytes</code> - A byte array.

**Returns:**

* A string object.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>enc</code> or <code>bytes</code> is
 null.

### DecodeToString
    public static String DecodeToString(ICharacterEncoding enc, byte[] bytes, int offset, int length)
Not documented yet. <p>In the .NET implementation, this method is
 implemented as an extension method to any object implementing
 ICharacterEncoding and can be called as follows:
 <code>enc.DecodeToString(bytes, offset, length)</code>. If the object's
 class already has a DecodeToString method with the same parameters,
 that method takes precedence over this extension method.</p>

**Parameters:**

* <code>enc</code> - An ICharacterEncoding object.

* <code>bytes</code> - A byte array.

* <code>offset</code> - A 32-bit signed integer.

* <code>length</code> - Another 32-bit signed integer.

**Returns:**

* A string object.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>enc</code> or <code>bytes</code> is
 null.

### EncodeToBytes
    public static byte[] EncodeToBytes(String str, ICharacterEncoding enc)
Not documented yet. <p>In the .NET implementation, this method is
 implemented as an extension method to any object implementing string
 and can be called as follows: <code>str.EncodeToBytes(enc)</code>. If the
 object's class already has a EncodeToBytes method with the same
 parameters, that method takes precedence over this extension
 method.</p>

**Parameters:**

* <code>str</code> - A string object.

* <code>enc</code> - An ICharacterEncoding object.

**Returns:**

* A byte array.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>str</code> or <code>enc</code> is
 null.

### EncodeToBytes
    public static void EncodeToBytes(String str, ICharacterEncoding enc, IWriter writer)
Not documented yet. <p>In the .NET implementation, this method is
 implemented as an extension method to any object implementing string
 and can be called as follows: <code>str.EncodeToBytes(enc, writer)</code>.
 If the object's class already has a EncodeToBytes method with the
 same parameters, that method takes precedence over this extension
 method.</p>

**Parameters:**

* <code>str</code> - Not documented yet.

* <code>enc</code> - Not documented yet.

* <code>writer</code> - Not documented yet. (3).

**Throws:**

* <code>NullPointerException</code> - The parameter <code>str</code> or <code>enc</code> is null.

### StringToInput
    public static ICharacterInput StringToInput(String str, int offset, int length)
Not documented yet. <p>In the .NET implementation, this method is
 implemented as an extension method to any object implementing string
 and can be called as follows: <code>str.StringToInput(offset,
 length)</code>. If the object's class already has a StringToInput method
 with the same parameters, that method takes precedence over this
 extension method.</p>

**Parameters:**

* <code>str</code> - A string object.

* <code>offset</code> - A 32-bit signed integer.

* <code>length</code> - Another 32-bit signed integer.

**Returns:**

* An ICharacterInput object.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>str</code> is null.

### InputToString
    public static String InputToString(ICharacterInput reader)
Reads Unicode characters from a character input and converts them to a text
 string. <p>In the .NET implementation, this method is implemented as
 an extension method to any object implementing ICharacterInput and
 can be called as follows: <code>reader.InputToString()</code>. If the
 object's class already has a InputToString method with the same
 parameters, that method takes precedence over this extension
 method.</p>

**Parameters:**

* <code>reader</code> - Not documented yet.

**Returns:**

* A string object.

### GetDecoderInput
    public static ICharacterInput GetDecoderInput(ICharacterEncoding encoding, IByteReader stream)
Converts a character encoding into a character input stream, given a
 streamable source of bytes. <p>In the .NET implementation, this
 method is implemented as an extension method to any object
 implementing ICharacterEncoding and can be called as follows:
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
 character encoding. Returns null if the name is null or empty, or if
 it names an unrecognized or unsupported encoding.
