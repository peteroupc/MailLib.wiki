# com.upokecenter.text.Idna

    public final class Idna extends java.lang.Object

Contains methods that implement Internationalized Domain Names
 in Applications (IDNA).
## Methods

* `static java.lang.String EncodeDomainName(java.lang.String value)`<br>
  Tries to encode each label of a domain name into PunyCode.
* `static boolean IsValidDomainName(java.lang.String str,
                 boolean lookupRules)`<br>

## Method Details

### EncodeDomainName
    public static java.lang.String EncodeDomainName(java.lang.String value)
Tries to encode each label of a domain name into PunyCode.

**Parameters:**

* <code>value</code> - A domain name.


**Returns:**

* The domain name where each label with non-ASCII characters
 is encoded into PunyCode. Labels where this is not possible remain
 unchanged.


**Throws:**

* <code>java.lang.NullPointerException</code> - Value is null.

### IsValidDomainName
    public static boolean IsValidDomainName(java.lang.String str,
                        boolean lookupRules)
