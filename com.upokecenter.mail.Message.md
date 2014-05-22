# com.upokecenter.mail.Message

    public final class Message extends java.lang.Object

Represents an email message. <p><b>Thread safety:</b> This class
 is mutable; its properties can be changed. None of its methods are
 designed to be thread safe. Therefore, access to objects from this
 class must be synchronized if multiple threads can access them at
 the same time.</p> <p>The following lists known deviations from
 the mail specifications (Internet Message Format and MIME):</p>
 <ul> <li>The content-transfer-encoding "quoted-printable" is
 treated as 7bit instead if it occurs in a message or body part with content
 type "multipart/*" or "message/*" (other than "message/global",
 "message/global-headers", "message/global-disposition-notification",
 or "message/global-delivery-status").</li> <li>Non-UTF-8 bytes
 appearing in header field values are replaced with replacement characters.
 Moreover, UTF-8 is parsed everywhere in header field values, even
 in those parts of some structured header fields where this appears
 not to be allowed.</li> <li>The To and Cc header fields are allowed
 to contain only comments and whitespace, but these "empty" header
 fields will be omitted when generating.</li> <li>There is no line
 length limit imposed when parsing quoted-printable or base64 encoded
 bodies.</li> <li>In non-MIME message bodies, in text/plain message
 bodies, and in the prologue and epilogue of multipart messages (which
 will be ignored), if the transfer encoding is absent or ((declared
 instanceof 7bit) ? (7bit)declared : null), any 8-bit bytes are replaced
 with question marks.</li> <li>If the transfer encoding is absent
 or ((declared instanceof 7bit) ? (7bit)declared : null), and the
 charset is declared to be <code>utf-8</code> , the transfer encoding
 is treated as 8bit instead.</li> <li>In text/html message bodies,
 if the transfer encoding is absent or ((declared instanceof 7bit)
 ? (7bit)declared : null), and the charset is declared to be <code>ascii</code>
 , <code>us-ascii</code> , "windows-1252", "windows-1251", or
 "iso-8859-*" (all single byte encodings), the transfer encoding
 is treated as 8bit instead.</li> <li>If the first line of the message
 starts with the word "From" followed by a space, it is skipped.</li>
 <li>The name <code>ascii</code> is treated as a synonym for <code>us-ascii</code>
 , despite being a reserved name under RFC 2046. The name <code>cp1252</code>
 is treated as a synonym for <code>windows-1252</code> , even though
 it's not an IANA registered alias.</li> <li>If a sequence of encoded
 words (RFC 2047) decodes to a string with a CTL character (U + 007F,
 or a character less than U + 0020 and not TAB) after being converted
 to Unicode, the encoded words are left un-decoded.</li> <li>This
 implementation can decode an encoded word that uses ISO-2022-JP
 (the only supported encoding that uses code switching) even if the
 encoded word's payload ends in a different mode from ASCII mode. (Each
 encoded word still starts in ASCII mode, though.)</li> </ul>
## Methods

* `Message()`<br>
* `Message(java.io.InputStream stream)`<br>
* `java.lang.String Generate()`<br>
  Generates this message's data in text form.
* `java.util.List<NamedAddress> getBccAddresses()`<br>
  Gets a value not documented yet.
* `byte[] GetBody()`<br>
  Gets the byte array for this message's body.
* `Message GetBodyMessage()`<br>
  Returns the mail message contained in this message's body.
* `java.lang.String getBodyString()`<br>
  Gets the body of this message as a Unicode string.
* `java.util.List<NamedAddress> getCCAddresses()`<br>
  Gets a list of addresses found in the CC header field or fields.
* `ContentDisposition getContentDisposition()`<br>
  Gets this message's content disposition.
* `MediaType getContentType()`<br>
  Gets this message's media type.
* `java.lang.String getFileName()`<br>
  Gets a filename suggested by this message for saving the message's
 body to a file.
* `java.util.List<NamedAddress> getFromAddresses()`<br>
  Gets a value not documented yet.
* `java.lang.String GetHeader(java.lang.String name)`<br>
  Gets the first instance of the header field with the specified name,
 comparing the field name in an ASCII case-insensitive manner.
* `java.util.List<java.util.Map.Entry<java.lang.String,java.lang.String>> getHeaderFields()`<br>
  Gets a snapshot of the header fields of this message.
* `java.util.List<java.lang.String> getHeaders()`<br>
  Deprecated. 
Use HeaderFields instead.
 Use HeaderFields instead.
* `java.util.List<Message> getParts()`<br>
  Gets a value not documented yet.
* `java.lang.String getSubject()`<br>
  Gets this message's subject.
* `java.util.List<NamedAddress> getToAddresses()`<br>
  Gets a list of addresses found in the To header field or fields.
* `Message RemoveHeader(java.lang.String name)`<br>
  Removes all instances of the given header field from this message.
* `void SetBody(byte[] bytes)`<br>
  Sets the body of this message to the given byte array.
* `void setContentDisposition(ContentDisposition value)`<br>
* `void setContentType(MediaType value)`<br>
* `Message SetHeader(java.lang.String name,
         java.lang.String value)`<br>
  Sets the value of this message's header field.
* `Message SetHtmlBody(java.lang.String str)`<br>
  Sets the body of this message to the specified string in HTML format.
* `void setSubject(java.lang.String value)`<br>
* `Message SetTextAndHtml(java.lang.String text,
              java.lang.String html)`<br>
  Sets the body of this message to a multipart body with plain text and
 HTML versions of the same message.
* `Message SetTextBody(java.lang.String str)`<br>
  Sets the body of this message to the specified plain text string.

## Constructors

* `Message()`<br>
* `Message(java.io.InputStream stream)`<br>

## Method Details

### getParts
    public java.util.List<Message> getParts()
Gets a value not documented yet.

**Returns:**

* A value not documented yet.

### getHeaders
    @Deprecated
public java.util.List<java.lang.String> getHeaders()
<span class="strong">Deprecated.</span>&nbsp;<i>Use HeaderFields instead.</i>

**Returns:**

* A snapshot of the header fields of this message. The list contains
 an alternating set of header field names and values, in the order they
 were declared in the message.

### getHeaderFields
    public java.util.List<java.util.Map.Entry<java.lang.String,java.lang.String>> getHeaderFields()
Gets a snapshot of the header fields of this message. For each item
 in the list, the key is the header field's name and the value is its value.

**Returns:**

* A snapshot of the header fields of this message.

### GetBody
    public byte[] GetBody()
Gets the byte array for this message's body.

**Returns:**

* A byte array.

### SetBody
    public void SetBody(byte[] bytes)
Sets the body of this message to the given byte array.

**Parameters:**

* <code>bytes</code> - A byte array.


**Throws:**

* <code>java.lang.NullPointerException</code> - Bytes is null.

### SetTextBody
    public Message SetTextBody(java.lang.String str)
Sets the body of this message to the specified plain text string. The
 character sequences CR, LF, and CR/LF will be converted to CR/LF line
 breaks. Unpaired surrogate code points will be replaced with replacement
 characters.

**Parameters:**

* <code>str</code> - A string object.


**Returns:**

* This instance.

### SetHtmlBody
    public Message SetHtmlBody(java.lang.String str)
Sets the body of this message to the specified string in HTML format.
 The character sequences CR, LF, and CR/LF will be converted to CR/LF
 line breaks. Unpaired surrogate code points will be replaced with
 replacement characters.

**Parameters:**

* <code>str</code> - A string object.


**Returns:**

* This instance.

### SetTextAndHtml
    public Message SetTextAndHtml(java.lang.String text,
                     java.lang.String html)
Sets the body of this message to a multipart body with plain text and
 HTML versions of the same message. The character sequences CR, LF,
 and CR/LF will be converted to CR/LF line breaks. Unpaired surrogate
 code points will be replaced with replacement characters.

**Parameters:**

* <code>text</code> - A string object.

* <code>html</code> - A string object. (2).


**Returns:**

* This instance.

### getFromAddresses
    public java.util.List<NamedAddress> getFromAddresses()
Gets a value not documented yet.

**Returns:**

* A value not documented yet.

### getToAddresses
    public java.util.List<NamedAddress> getToAddresses()
Gets a list of addresses found in the To header field or fields.

**Returns:**

* A list of addresses found in the To header field or fields.

### getCCAddresses
    public java.util.List<NamedAddress> getCCAddresses()
Gets a list of addresses found in the CC header field or fields.

**Returns:**

* A list of addresses found in the CC header field or fields.

### getBccAddresses
    public java.util.List<NamedAddress> getBccAddresses()
Gets a value not documented yet.

**Returns:**

* A value not documented yet.

### getSubject
    public java.lang.String getSubject()
Gets this message's subject.

**Returns:**

* This message's subject.

### setSubject
    public void setSubject(java.lang.String value)
### getBodyString
    public java.lang.String getBodyString()
Gets the body of this message as a Unicode string.

**Returns:**

* The body of this message as a Unicode string.


**Throws:**

* <code>java.lang.UnsupportedOperationException</code> - This message has no character encoding
 declared on it, or the character encoding is not supported.

### GetBodyMessage
    public Message GetBodyMessage()
Returns the mail message contained in this message's body.

**Returns:**

* A message object if this object's content type is "message/rfc822",
 "message/news", or "message/global", or null otherwise.

### getContentType
    public MediaType getContentType()
Gets this message's media type.

**Returns:**

* This message's media type.

### setContentType
    public void setContentType(MediaType value)
### getContentDisposition
    public ContentDisposition getContentDisposition()
Gets this message's content disposition.

**Returns:**

* This message's content disposition, or null if none is specified.

### setContentDisposition
    public void setContentDisposition(ContentDisposition value)
### getFileName
    public java.lang.String getFileName()
Gets a filename suggested by this message for saving the message's
 body to a file.

**Returns:**

* A suggested name for the file, or the empty string if there
 is no filename suggested by the content type or content disposition.

### GetHeader
    public java.lang.String GetHeader(java.lang.String name)
Gets the first instance of the header field with the specified name,
 comparing the field name in an ASCII case-insensitive manner.

**Parameters:**

* <code>name</code> - The name of a header field.


**Returns:**

* The value of the first header field with that name, or null
 if there is none.


**Throws:**

* <code>java.lang.NullPointerException</code> - Name is null.

### SetHeader
    public Message SetHeader(java.lang.String name,
                java.lang.String value)
Sets the value of this message's header field. If a header field with
 the same name exists, its value is replaced.

**Parameters:**

* <code>name</code> - The name of a header field, such as "from" or
 "subject".

* <code>value</code> - The header field's value.


**Returns:**

* This instance.


**Throws:**

* <code>java.lang.IllegalArgumentException</code> - The header field name is too long
 or contains an invalid character, or the header field's value is syntactically
 invalid.

### RemoveHeader
    public Message RemoveHeader(java.lang.String name)
Removes all instances of the given header field from this message.
 If this is a multipart message, the header field is not removed from
 its body part headers.

**Parameters:**

* <code>name</code> - The name of the header field to remove.


**Returns:**

* This instance.

### Generate
    public java.lang.String Generate()
Generates this message's data in text form.<p>The generated message
 will always be 7-bit ASCII, and the transfer encoding will always
 be 7bit, quoted-printable, or base64 (the declared transfer encoding
 for this message will be ignored).</p> <p>The following applies
 to the From, To, Cc, and Bcc header fields. If the header field has an
 invalid syntax or has no addresses, this method will generate a synthetic
 header field with the display-name set to the contents of all of the
 header fields with the same name, and the address set to <code>me@[header-name]-address.invalid</code>
 as the address (a <code>.invalid</code> address is a reserved address
 that can never belong to anyone). </p>

**Returns:**

* The generated message.


**Throws:**

* <code>MessageDataException</code> - The message can't be generated.

