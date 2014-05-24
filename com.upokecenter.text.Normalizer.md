# com.upokecenter.text.Normalizer

    public final class Normalizer extends Object

Implements the Unicode normalization algorithm and contains methods
 and functionality to test and convert Unicode strings for Unicode
 normalization.
## Methods

* `Normalizer(String str,
          Normalization form)`<br>
* `static boolean IsNormalized(String str,
            Normalization form)`<br>
  Not documented yet.
* `static String Normalize(String str,
         Normalization form)`<br>
* `int Read(int[] chars,
    int index,
    int length)`<br>
  Not documented yet.
* `int ReadChar()`<br>

## Constructors

* `Normalizer(String str,
          Normalization form)`<br>

## Method Details

### Normalize
    public static String Normalize(String str,
               Normalization form)
### IsNormalized
    public static boolean IsNormalized(String str,
                   Normalization form)
Not documented yet.

**Parameters:**

* <code>str</code> - A string object.

* <code>form</code> - A Normalization object.


**Returns:**

* A Boolean object.

### ReadChar
    public int ReadChar()
### Read
    public int Read(int[] chars,
       int index,
       int length)
Not documented yet.

**Parameters:**

* <code>chars</code> - An array of 32-bit unsigned integers.

* <code>index</code> - A 32-bit signed integer. (2).

* <code>length</code> - A 32-bit signed integer. (3).


**Returns:**

* A 32-bit signed integer.

