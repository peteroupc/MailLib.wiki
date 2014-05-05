# com.upokecenter.text.Normalizer

    public final class Normalizer extends Object implements ICharacterInput

Implements the Unicode normalization algorithm and contains methods
 and functionality to test and convert Unicode strings for Unicode
 normalization.
## Methods

* `Normalizer(ICharacterInput input)`<br>
  Initializes a new instance of the Normalizer class using Normalization
 Form C.
* `Normalizer(ICharacterInput stream,
          Normalization form)`<br>
* `Normalizer(List<Integer> characterList)`<br>
  Initializes a new instance of the Normalizer class using Normalization
 Form C.
* `Normalizer(List<Integer> characterList,
          Normalization form)`<br>
  Initializes a new instance of the Normalizer class using the given
 normalization form.
* `Normalizer(String str)`<br>
  Initializes a new instance of the Normalizer class using Normalization
 Form C.
* `Normalizer(String str,
          Normalization form)`<br>
* `static List<Integer> GetChars(ICharacterInput str,
        Normalization form)`<br>
* `static List<Integer> GetChars(String str,
        Normalization form)`<br>
* `static boolean IsNormalized(ICharacterInput chars,
            Normalization form)`<br>
* `static boolean IsNormalized(List<Integer> charList,
            Normalization form)`<br>
* `static boolean IsNormalized(String str)`<br>
  Returns whether this string is in Unicode normalization form C.
* `static boolean IsNormalized(String str,
            Normalization form)`<br>
  Returns whether this string is in a given Unicode normalization form.
* `static String Normalize(String str)`<br>
  Converts a string to Unicode normalization form C.
* `static String Normalize(String str,
         Normalization form)`<br>
* `int Read(int[] chars,
    int index,
    int length)`<br>
  Not documented yet.
* `int ReadChar()`<br>

## Constructors

* `Normalizer(ICharacterInput input)`<br>
  Initializes a new instance of the Normalizer class using Normalization
 Form C.
* `Normalizer(ICharacterInput stream,
          Normalization form)`<br>
* `Normalizer(List<Integer> characterList)`<br>
  Initializes a new instance of the Normalizer class using Normalization
 Form C.
* `Normalizer(List<Integer> characterList,
          Normalization form)`<br>
  Initializes a new instance of the Normalizer class using the given
 normalization form.
* `Normalizer(String str)`<br>
  Initializes a new instance of the Normalizer class using Normalization
 Form C.
* `Normalizer(String str,
          Normalization form)`<br>

## Method Details

### GetChars
    public static List<Integer> GetChars(String str,
                     Normalization form)
### Normalize
    public static String Normalize(String str)
Converts a string to Unicode normalization form C.

**Parameters:**

* <code>str</code> - A string. Cannot be null.


**Returns:**

* The normalized string. Unpaired surrogate code points are
 replaced with the replacement character (U + FFFD).

### Normalize
    public static String Normalize(String str,
               Normalization form)
### GetChars
    public static List<Integer> GetChars(ICharacterInput str,
                     Normalization form)
### IsNormalized
    public static boolean IsNormalized(String str)
Returns whether this string is in Unicode normalization form C.

**Parameters:**

* <code>str</code> - A string. Can be null.


**Returns:**

* True if the string is in normalization form C; false otherwise,
 including if the string is null or contains an unpaired surrogate
 code point.

### IsNormalized
    public static boolean IsNormalized(String str,
                   Normalization form)
Returns whether this string is in a given Unicode normalization form.

**Parameters:**

* <code>str</code> - A string object.

* <code>form</code> - A Normalization object.


**Returns:**

* A Boolean object.

### IsNormalized
    public static boolean IsNormalized(ICharacterInput chars,
                   Normalization form)
### IsNormalized
    public static boolean IsNormalized(List<Integer> charList,
                   Normalization form)
### ReadChar
    public int ReadChar()

**Specified by:**

* <code>ReadChar</code>&nbsp;in interface&nbsp;<code>ICharacterInput</code>

### Read
    public int Read(int[] chars,
       int index,
       int length)
Not documented yet.

**Specified by:**

* <code>Read</code>&nbsp;in interface&nbsp;<code>ICharacterInput</code>


**Parameters:**

* <code>chars</code> - An array of 32-bit unsigned integers.

* <code>index</code> - A 32-bit signed integer. (2).

* <code>length</code> - A 32-bit signed integer. (3).


**Returns:**

* A 32-bit signed integer.

