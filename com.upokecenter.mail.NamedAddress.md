# com.upokecenter.mail.NamedAddress

    public class NamedAddress extends Object

Represents an email address and a name for that address.
## Methods

* `NamedAddress(String address)`<br>
* `NamedAddress(String displayName,
            Address address)`<br>
* `NamedAddress(String groupName,
            List<NamedAddress> mailboxes)`<br>
* `NamedAddress(String displayName,
            String address)`<br>
* `NamedAddress(String displayName,
            String localPart,
            String domain)`<br>
* `Address getAddress()`<br>
  Gets a value not documented yet.
* `List<NamedAddress> getGroupAddresses()`<br>
  Gets a value not documented yet.
* `String getName()`<br>
  Gets the display name for this email address.
* `boolean isGroup()`<br>
  Gets a value indicating whether this represents a group of addresses
 rather than a single address.
* `String toString()`<br>
  Converts this object to a text string.

## Constructors

* `NamedAddress(String address)`<br>
* `NamedAddress(String displayName,
            Address address)`<br>
* `NamedAddress(String groupName,
            List<NamedAddress> mailboxes)`<br>
* `NamedAddress(String displayName,
            String address)`<br>
* `NamedAddress(String displayName,
            String localPart,
            String domain)`<br>

## Method Details

### getName
    public String getName()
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

* True if this represents a group of addresses; otherwise,
 false..

### toString
    public String toString()
Converts this object to a text string.

**Overrides:**

* <code>toString</code>&nbsp;in class&nbsp;<code>Object</code>


**Returns:**

* A string representation of this object.

### getGroupAddresses
    public List<NamedAddress> getGroupAddresses()
Gets a value not documented yet.

**Returns:**

* A value not documented yet.

