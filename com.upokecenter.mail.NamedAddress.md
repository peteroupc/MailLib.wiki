# com.upokecenter.mail.NamedAddress

    public class NamedAddress extends java.lang.Object

Represents an email address and a name for that address.
## Methods

* `NamedAddress(java.lang.String address)`<br>
 Initializes a new instance of the NamedAddress class.
* `NamedAddress(java.lang.String displayName,
            Address address)`<br>
 Initializes a new instance of the NamedAddress class.
* `NamedAddress(java.lang.String groupName,
            java.util.List<NamedAddress> mailboxes)`<br>
 Initializes a new instance of the NamedAddress class.
* `NamedAddress(java.lang.String displayName,
            java.lang.String address)`<br>
 Initializes a new instance of the NamedAddress class using the given display
 name and email address.
* `NamedAddress(java.lang.String displayName,
            java.lang.String localPart,
            java.lang.String domain)`<br>
 Initializes a new instance of the NamedAddress class using the given name
 and an email address made up of its local part and domain.
* `Address getAddress()`<br>
 Gets the email address associated with this object.
* `java.util.List<NamedAddress> getGroupAddresses()`<br>
 Gets a read-only list of addresses that make up the group, if this object
 represents a group, or an empty list otherwise.
* `java.lang.String getName()`<br>
 Gets the display name for this email address.
* `boolean isGroup()`<br>
 Gets a value indicating whether this represents a group of addresses rather
 than a single address.
* `java.lang.String toString()`<br>
 Converts this object to a text string.

## Constructors

* `NamedAddress(java.lang.String address)`<br>
 Initializes a new instance of the NamedAddress class.
* `NamedAddress(java.lang.String displayName,
            Address address)`<br>
 Initializes a new instance of the NamedAddress class.
* `NamedAddress(java.lang.String groupName,
            java.util.List<NamedAddress> mailboxes)`<br>
 Initializes a new instance of the NamedAddress class.
* `NamedAddress(java.lang.String displayName,
            java.lang.String address)`<br>
 Initializes a new instance of the NamedAddress class using the given display
 name and email address.
* `NamedAddress(java.lang.String displayName,
            java.lang.String localPart,
            java.lang.String domain)`<br>
 Initializes a new instance of the NamedAddress class using the given name
 and an email address made up of its local part and domain.

## Method Details

### NamedAddress
    public NamedAddress(java.lang.String address)
Initializes a new instance of the NamedAddress class.

**Parameters:**

* <code>address</code> - A string object.

**Throws:**

* <code>java.lang.NullPointerException</code> - The parameter <code>address</code> is null.

### NamedAddress
    public NamedAddress(java.lang.String displayName, java.lang.String address)
Initializes a new instance of the NamedAddress class using the given display
 name and email address.

**Parameters:**

* <code>displayName</code> - A string object.

* <code>address</code> - Another string object.

**Throws:**

* <code>java.lang.NullPointerException</code> - The parameter <code>address</code> is null.

### NamedAddress
    public NamedAddress(java.lang.String displayName, Address address)
Initializes a new instance of the NamedAddress class.

**Parameters:**

* <code>displayName</code> - A string object.

* <code>address</code> - An email address.

**Throws:**

* <code>java.lang.NullPointerException</code> - The parameter <code>address</code> is null.

### NamedAddress
    public NamedAddress(java.lang.String displayName, java.lang.String localPart, java.lang.String domain)
Initializes a new instance of the NamedAddress class using the given name
 and an email address made up of its local part and domain.

**Parameters:**

* <code>displayName</code> - A string object.

* <code>localPart</code> - Another string object.

* <code>domain</code> - A string object. (3).

**Throws:**

* <code>java.lang.NullPointerException</code> - The parameter <code>localPart</code> or <code>domain</code> is null.

### NamedAddress
    public NamedAddress(java.lang.String groupName, java.util.List<NamedAddress> mailboxes)
Initializes a new instance of the NamedAddress class.

**Parameters:**

* <code>groupName</code> - A string object.

* <code>mailboxes</code> - An List object.

**Throws:**

* <code>java.lang.NullPointerException</code> - The parameter <code>groupName</code> or <code>mailboxes</code> is null.

### getName
    public final java.lang.String getName()
Gets the display name for this email address.

**Returns:**

* The display name for this email address.

### getAddress
    public final Address getAddress()
Gets the email address associated with this object.

**Returns:**

* The email address associated with this object.

### isGroup
    public final boolean isGroup()
Gets a value indicating whether this represents a group of addresses rather
 than a single address.

**Returns:**

* True if this represents a group of addresses; otherwise, false.

### toString
    public java.lang.String toString()
Converts this object to a text string.

**Overrides:**

* <code>toString</code>&nbsp;in class&nbsp;<code>java.lang.Object</code>

**Returns:**

* A string representation of this object.

### getGroupAddresses
    public final java.util.List<NamedAddress> getGroupAddresses()
Gets a read-only list of addresses that make up the group, if this object
 represents a group, or an empty list otherwise.

**Returns:**

* A list of address that make up the group, if this object represents
 a group, or an empty list otherwise.
