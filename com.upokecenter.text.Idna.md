# com.upokecenter.text.Idna

    public final class Idna extends Object

<p>Contains methods that implement Internationalized Domain Names
 in Applications (IDNA).</p> <p>NOTICE: While this class's source
 code is in the public domain, the class uses two internal classes,
 called NormalizationData and IdnaData, that includes data derived
 from the Unicode Character Database. See the documentation for the
 Normalizer class for the permission notice for the Unicode Character
 Database.</p>
## Methods

* `static String EncodeDomainName(String value)`<br>
  Tries to encode each label of a domain name into PunyCode.
* `static boolean IsValidDomainName(String str,
                 boolean lookupRules)`<br>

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
