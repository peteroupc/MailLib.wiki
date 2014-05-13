# com.upokecenter.util.NormalizerLite

    public final class NormalizerLite extends Object

Implements the Unicode normalization algorithm and contains methods
 and functionality to test and convert Unicode strings for Unicode
 normalization.
## Methods

* `NormalizerLite(String str,
              int index,
              int length,
              PeterO.Text.Normalization form)`<br>
* `NormalizerLite(String str,
              PeterO.Text.Normalization form)`<br>
* `static boolean IsNormalized(String str,
            PeterO.Text.Normalization form)`<br>
* `static String Normalize(String str,
         PeterO.Text.Normalization form)`<br>
* `int Read(int[] chars,
    int index,
    int length)`<br>
  Not documented yet.
* `int ReadChar()`<br>

## Constructors

* `NormalizerLite(String str,
              int index,
              int length,
              PeterO.Text.Normalization form)`<br>
* `NormalizerLite(String str,
              PeterO.Text.Normalization form)`<br>

## Method Details

### Normalize
    public static String Normalize(String str,
               PeterO.Text.Normalization form)
### IsNormalized
    public static boolean IsNormalized(String str,
                   PeterO.Text.Normalization form)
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

