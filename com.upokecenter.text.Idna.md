# com.upokecenter.text.Idna

    public class Idna extends Object

Contains methods that implement Internationalized Domain Names
 in Applications (IDNA).
## Methods

* `Idna()`<br>
* `static String EncodeDomainName(String value)`<br>
  Tries to encode each label of a domain name into PunyCode.
* `static boolean IsValidDomainName(String str,
                 boolean lookupRules)`<br>

## Constructors

* `Idna()`<br>

## Method Details

### EncodeDomainName
    public static String EncodeDomainName(String value)
Tries to encode each label of a domain name into PunyCode.

**Parameters:**

* <code>value</code> - A domain name.


**Returns:**

* The domain name where each label with non-ASCII characters
 is encoded into PunyCode. Labels where this is not possible remain
 unchanged.


**Throws:**

* <code>NullPointerException</code> - Value is null.

### IsValidDomainName
    public static boolean IsValidDomainName(String str,
                        boolean lookupRules)
