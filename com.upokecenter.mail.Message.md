# com.upokecenter.mail.Message

    public final class Message extends Object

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
 with question marks.</li> <li>The name <code>ascii</code> is treated
 as a synonym for <code>us-ascii</code> , despite being a reserved
 name under RFC 2046.</li> <li>If a sequence of encoded words (RFC
 2047) decodes to a string with a CTL character (U + 007F, or a character
 less than U + 0020 and not TAB) after being converted to Unicode, the
 encoded words are left un-decoded.</li> </ul>
## Methods

* `Message()`<br>
* `Message(InputStream stream)`<br>
* `String Generate()`<br>
  Generates this message's data in text form.
* `List<NamedAddress> getBccAddresses()`<br>
  Gets a value not documented yet.
* `byte[] GetBody()`<br>
  Gets a value not documented yet.
* `Message GetBodyMessage()`<br>
  Returns the mail message contained in this message's body.
* `String getBodyString()`<br>
  Gets a value not documented yet.
* `List<NamedAddress> getCCAddresses()`<br>
  Gets a list of addresses found in the CC header field or fields.
* `ContentDisposition getContentDisposition()`<br>
  Gets this message's content disposition.
* `MediaType getContentType()`<br>
  Gets this message's media type.
* `List<NamedAddress> getFromAddresses()`<br>
  Gets a value not documented yet.
* `String GetHeader(String name)`<br>
  Gets the first instance of the header field with the specified name,
 comparing the field name in an ASCII case-insensitive manner.
* `List<String> getHeaders()`<br>
  Gets a snapshot of the header fields of this message.
* `List<Message> getParts()`<br>
  Gets a value not documented yet.
* `String getSubject()`<br>
  Gets this message's subject.
* `List<NamedAddress> getToAddresses()`<br>
  Gets a list of addresses found in the To header field or fields.
* `Message RemoveHeader(String name)`<br>
  Not documented yet.
* `void setContentDisposition(ContentDisposition value)`<br>
* `void setContentType(MediaType value)`<br>
* `Message SetHeader(String name,
         String value)`<br>
  Sets the value of this message's header field.
* `Message SetHtmlBody(String str)`<br>
  Sets the body of this message to the specified string in HTML format.
* `void setSubject(String value)`<br>
* `Message SetTextAndHtml(String text,
              String html)`<br>
  Sets the body of this message to a multipart body with plain text and
 HTML versions of the same message.
* `Message SetTextBody(String str)`<br>
  Sets the body of this message to the specified plain text string.

## Constructors

* `Message()`<br>
* `Message(InputStream stream)`<br>

## Method Details

### getParts
    public List<Message> getParts()
Gets a value not documented yet.

**Returns:**

* A value not documented yet.

### getHeaders
    public List<String> getHeaders()
Gets a snapshot of the header fields of this message. The list contains
 an alternating set of header field names and values, in the order they
 were declared in the message.

**Returns:**

* A snapshot of the header fields of this message. The list contains
 an alternating set of header field names and values, in the order they
 were declared in the message.

### GetBody
    public byte[] GetBody()
Gets a value not documented yet.

**Returns:**

* A byte array.

### SetTextBody
    public Message SetTextBody(String str)
Sets the body of this message to the specified plain text string. The
 character sequences CR, LF, and CR/LF will be converted to CR/LF line
 breaks. Unpaired surrogate code points will be replaced with replacement
 characters.

**Parameters:**

* <code>str</code> - A string object.


**Returns:**

* This instance.

### SetHtmlBody
    public Message SetHtmlBody(String str)
Sets the body of this message to the specified string in HTML format.
 The character sequences CR, LF, and CR/LF will be converted to CR/LF
 line breaks. Unpaired surrogate code points will be replaced with
 replacement characters.

**Parameters:**

* <code>str</code> - A string object.


**Returns:**

* This instance.

### SetTextAndHtml
    public Message SetTextAndHtml(String text,
                     String html)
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
    public List<NamedAddress> getFromAddresses()
Gets a value not documented yet.

**Returns:**

* A value not documented yet.

### getToAddresses
    public List<NamedAddress> getToAddresses()
Gets a list of addresses found in the To header field or fields.

**Returns:**

* A list of addresses found in the To header field or fields.

### getCCAddresses
    public List<NamedAddress> getCCAddresses()
Gets a list of addresses found in the CC header field or fields.

**Returns:**

* A list of addresses found in the CC header field or fields.

### getBccAddresses
    public List<NamedAddress> getBccAddresses()
Gets a value not documented yet.

**Returns:**

* A value not documented yet.

### getSubject
    public String getSubject()
Gets this message's subject.

**Returns:**

* This message's subject.

### setSubject
    public void setSubject(String value)
### getBodyString
    public String getBodyString()
Gets a value not documented yet.

**Returns:**

* A value not documented yet.

### GetBodyMessage
    public Message GetBodyMessage()
Returns the mail message contained in this message's body.

**Returns:**

* A message object if this object's content type is "message/rfc822"
 or "message/global", or null otherwise.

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
### GetHeader
    public String GetHeader(String name)
Gets the first instance of the header field with the specified name,
 comparing the field name in an ASCII case-insensitive manner.

**Parameters:**

* <code>name</code> - A string object.


**Returns:**

* The value of the first header field with that name, or null
 if there is none.

### SetHeader
    public Message SetHeader(String name,
                String value)
Sets the value of this message's header field. If a header field with
 the same name exists, its value is replaced.

**Parameters:**

* <code>name</code> - The name of a header field, such as "from" or
 "subject".

* <code>value</code> - The header field's value.


**Returns:**

* This instance.


**Throws:**

* <code>IllegalArgumentException</code> - The header field name is too long
 or contains an invalid character, or the header field's value is syntactically
 invalid.

### RemoveHeader
    public Message RemoveHeader(String name)
Not documented yet.

**Parameters:**

* <code>name</code> - A string object.


**Returns:**

* A Message object.

### Generate
    public String Generate()
Generates this message's data in text form.<p>The generated message
 will always be 7-bit ASCII, and the transfer encoding will always
 be 7bit, quoted-printable, or base64 (the declared transfer encoding
 for this message will be ignored).</p> <p> If the From header field
 has an invalid syntax or has no addresses, or if the field is missing,
 this method will generate a synthetic From field with the contents
 of the previous From field or fields as the name, and the address <code>me@author-address.invalid</code>
 as the address (a <code>.invalid</code> address is a reserved address
 that can never belong to anyone). </p>

**Returns:**

* The generated message.

