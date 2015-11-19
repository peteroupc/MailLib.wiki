# com.upokecenter.mail.Address

    public class Address extends java.lang.Object

Represents an email address.
## Methods

* `Address(java.lang.String addressValue)`<br>
 Initializes a new instance of the Address class.
* `java.lang.String getDomain()`<br>
 Gets the domain of this email address (the part after the "@" sign).
* `java.lang.String getLocalPart()`<br>
 Gets the local part of this email address (the part before the "@" sign).
* `java.lang.String toString()`<br>
 Converts this address object to a text string.

## Constructors

* `Address(java.lang.String addressValue)`<br>
 Initializes a new instance of the Address class.

## Method Details

### Address
    public Address(java.lang.String addressValue)
Initializes a new instance of the Address class.

**Parameters:**

* <code>addressValue</code> - An email address.

**Throws:**

* <code>java.lang.NullPointerException</code> - The parameter <code>addressValue</code> is null.

* <code>java.lang.IllegalArgumentException</code> - The email address contains invalid syntax. For
 example, it doesn't contain an '@' sign or either side of the '@'
 contains invalid characters, the address is too long, or the address
 contains comments (text within parentheses).

### Address
    public Address(java.lang.String addressValue)
Initializes a new instance of the Address class.

**Parameters:**

* <code>addressValue</code> - An email address.

**Throws:**

* <code>java.lang.NullPointerException</code> - The parameter <code>addressValue</code> is null.

* <code>java.lang.IllegalArgumentException</code> - The email address contains invalid syntax. For
 example, it doesn't contain an '@' sign or either side of the '@'
 contains invalid characters, the address is too long, or the address
 contains comments (text within parentheses).

### getLocalPart
    public final java.lang.String getLocalPart()
Gets the local part of this email address (the part before the "@" sign).

**Returns:**

* The local part of this email address (the part before the "@" sign).

### toString
    public java.lang.String toString()
Converts this address object to a text string.

**Overrides:**

* <code>toString</code>&nbsp;in class&nbsp;<code>java.lang.Object</code>

**Returns:**

* A string representation of this object.

### getDomain
    public final java.lang.String getDomain()
Gets the domain of this email address (the part after the "@" sign).

**Returns:**

* The domain of this email address (the part after the "@" sign).
