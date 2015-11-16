# com.upokecenter.mail.Address

    public class Address extends Object

Represents an email address.
## Methods

* `Address(String addressValue)`<br>
 Initializes a new instance of the Address class.
* `String getDomain()`<br>
 Gets the domain of this email address (the part after the "@" sign).
* `String getLocalPart()`<br>
 Gets the local part of this email address (the part before the "@" sign).
* `String toString()`<br>
 Converts this address object to a text string.

## Constructors

* `Address(String addressValue)`<br>
 Initializes a new instance of the Address class.

## Method Details

### Address
    public Address(String addressValue)
Initializes a new instance of the Address class.

**Parameters:**

* <code>addressValue</code> - An email address.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>addressValue</code> is null.

### Address
    public Address(String addressValue)
Initializes a new instance of the Address class.

**Parameters:**

* <code>addressValue</code> - An email address.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>addressValue</code> is null.

### getLocalPart
    public final String getLocalPart()
Gets the local part of this email address (the part before the "@" sign).

**Returns:**

* The local part of this email address (the part before the "@" sign).

### toString
    public String toString()
Converts this address object to a text string.

**Overrides:**

* <code>toString</code>&nbsp;in class&nbsp;<code>Object</code>

**Returns:**

* A string representation of this object.

### getDomain
    public final String getDomain()
Gets the domain of this email address (the part after the "@" sign).

**Returns:**

* The domain of this email address (the part after the "@" sign).
