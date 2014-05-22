# com.upokecenter.mail.NamedAddress

    public class NamedAddress extends java.lang.Object

Represents an email address and a name for that address.
## Methods

* `NamedAddress(java.lang.String address)`<br>
* `NamedAddress(java.lang.String displayName,
            Address address)`<br>
* `NamedAddress(java.lang.String groupName,
            java.util.List<NamedAddress> mailboxes)`<br>
* `NamedAddress(java.lang.String displayName,
            java.lang.String address)`<br>
* `NamedAddress(java.lang.String displayName,
            java.lang.String localPart,
            java.lang.String domain)`<br>
* `Address getAddress()`<br>
  Gets a value not documented yet.
* `java.util.List<NamedAddress> getGroupAddresses()`<br>
  Gets a value not documented yet.
* `java.lang.String getName()`<br>
  Gets the display name for this email address.
* `boolean isGroup()`<br>
  Gets a value indicating whether this represents a group of addresses
 rather than a single address.
* `java.lang.String toString()`<br>
  Converts this object to a text string.

## Constructors

* `NamedAddress(java.lang.String address)`<br>
* `NamedAddress(java.lang.String displayName,
            Address address)`<br>
* `NamedAddress(java.lang.String groupName,
            java.util.List<NamedAddress> mailboxes)`<br>
* `NamedAddress(java.lang.String displayName,
            java.lang.String address)`<br>
* `NamedAddress(java.lang.String displayName,
            java.lang.String localPart,
            java.lang.String domain)`<br>

## Method Details

### getName
    public java.lang.String getName()
Gets the display name for this email address.

**Returns:**

* The display name for this email address.

### getAddress
    public Address getAddress()
Gets a value not documented yet.

**Returns:**

* A value not documented yet.

### isGroup
    public boolean isGroup()
Gets a value indicating whether this represents a group of addresses
 rather than a single address.

**Returns:**

* Whether this represents a group of addresses.

### toString
    public java.lang.String toString()
Converts this object to a text string.

**Overrides:**

* <code>toString</code>&nbsp;in class&nbsp;<code>java.lang.Object</code>


**Returns:**

* A string representation of this object.

### getGroupAddresses
    public java.util.List<NamedAddress> getGroupAddresses()
Gets a value not documented yet.

**Returns:**

* A value not documented yet.

