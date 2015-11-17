# com.upokecenter.text.Idna

    public final class Idna extends Object

<p>Contains methods that implement Internationalized Domain Names in
 Applications (IDNA). IDNA enables using a wider range of letters,
 numbers, and certain other characters in domain names.</p> <p>NOTICE:
 While this class's source code is in the public domain, the class
 uses two internal classes, called <code>NormalizationData</code> and
 <code>IdnaData</code> , that include data derived from the Unicode
 Character Database. See the documentation for the
 NormalizingCharacterInput class for the permission notice for the
 Unicode Character Database.</p>
## Methods

* `static String EncodeDomainName(String value)`<br>
 Tries to encode each label of a domain name into Punycode.
* `static boolean IsValidDomainName(String str,
                 boolean lookupRules)`<br>
 Not documented yet.

## Method Details

### EncodeDomainName
    public static String EncodeDomainName(String value)
Tries to encode each label of a domain name into Punycode.

**Parameters:**

* <code>value</code> - A domain name.

**Returns:**

* The domain name where each label with non-ASCII characters is
 encoded into Punycode. Labels where this is not possible remain
 unchanged.

**Throws:**

* <code>NullPointerException</code> - Value is null.

### IsValidDomainName
    public static boolean IsValidDomainName(String str, boolean lookupRules)
Not documented yet.

**Parameters:**

* <code>str</code> - A string object.

* <code>lookupRules</code> - Another Boolean object.

**Returns:**

* A Boolean object.
