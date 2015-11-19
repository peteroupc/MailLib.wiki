# com.upokecenter.text.Idna

    public final class Idna extends java.lang.Object

<p>Contains methods that implement Internationalized Domain Names in
 Applications (IDNA). IDNA enables using a wider range of letters,
 numbers, and certain other characters in domain names.</p> <p>NOTICE:
 While this class's source code is in the public domain, the class
 uses two internal classes, called <code>NormalizationData</code> and
 <code>IdnaData</code>, that include data derived from the Unicode Character
 Database. See the documentation for the NormalizingCharacterInput
 class for the permission notice for the Unicode Character
 Database.</p>
## Methods

* `static java.lang.String EncodeDomainName(java.lang.String value)`<br>
 Tries to encode each label of a domain name into Punycode.
* `static boolean IsValidDomainName(java.lang.String str,
                 boolean lookupRules)`<br>
 Determines whether the given string is a syntactically valid domain name.

## Method Details

### EncodeDomainName
    public static java.lang.String EncodeDomainName(java.lang.String value)
Tries to encode each label of a domain name into Punycode.

**Parameters:**

* <code>value</code> - A domain name.

**Returns:**

* The domain name where each label with non-ASCII characters is
 encoded into Punycode. Labels where this is not possible remain
 unchanged.

**Throws:**

* <code>java.lang.NullPointerException</code> - Value is null.

### IsValidDomainName
    public static boolean IsValidDomainName(java.lang.String str, boolean lookupRules)
Determines whether the given string is a syntactically valid domain name.

**Parameters:**

* <code>str</code> - A string object.

* <code>lookupRules</code> - If true, uses rules to apply when looking up the string
 as a domain name. If false, uses rules to apply when registering the
 string as a domain name.

**Returns:**

* True if the given string is a syntactically valid domain name;
 otherwise; false.
