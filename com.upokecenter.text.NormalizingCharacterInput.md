# com.upokecenter.text.NormalizingCharacterInput

    public final class NormalizingCharacterInput extends Object implements ICharacterInput

<p>Implements the Unicode normalization algorithm and contains
 methods and functionality to test and convert Unicode strings for
 Unicode normalization. This is similar to the Normalizer class,
 except it implements the ICharacterInput interface.</p> <p>NOTICE:
 While this class's source code is in the public domain, the class uses
 an class, called NormalizationData, that includes data
 derived from the Unicode Character Database. See the documentation
 for the Normalizer class for the permission notice for the Unicode
 Character Database.</p>
## Methods

* `NormalizingCharacterInput(ICharacterInput input)`<br>
  Initializes a new instance of the NormalizingCharacterInput class
 using Normalization Form C.
* `NormalizingCharacterInput(ICharacterInput stream,
                         Normalization form)`<br>
* `NormalizingCharacterInput(List<Integer> characterList)`<br>
  Initializes a new instance of the NormalizingCharacterInput class
 using Normalization Form C.
* `NormalizingCharacterInput(List<Integer> characterList,
                         Normalization form)`<br>
  Initializes a new instance of the NormalizingCharacterInput class
 using the given normalization form.
* `NormalizingCharacterInput(String str)`<br>
  Initializes a new instance of the NormalizingCharacterInput class
 using Normalization Form C.
* `NormalizingCharacterInput(String str,
                         int index,
                         int length,
                         Normalization form)`<br>
* `NormalizingCharacterInput(String str,
                         Normalization form)`<br>
* `static List<Integer> GetChars(ICharacterInput str,
        Normalization form)`<br>
* `static List<Integer> GetChars(String str,
        Normalization form)`<br>
* `static boolean IsNormalized(ICharacterInput chars,
            Normalization form)`<br>
* `static boolean IsNormalized(List<Integer> charList,
            Normalization form)`<br>
* `static boolean IsNormalized(String str,
            Normalization form)`<br>
* `int Read(int[] chars,
    int index,
    int length)`<br>
  Not documented yet.
* `int ReadChar()`<br>

## Constructors

* `NormalizingCharacterInput(ICharacterInput input)`<br>
  Initializes a new instance of the NormalizingCharacterInput class
 using Normalization Form C.
* `NormalizingCharacterInput(ICharacterInput stream,
                         Normalization form)`<br>
* `NormalizingCharacterInput(List<Integer> characterList)`<br>
  Initializes a new instance of the NormalizingCharacterInput class
 using Normalization Form C.
* `NormalizingCharacterInput(List<Integer> characterList,
                         Normalization form)`<br>
  Initializes a new instance of the NormalizingCharacterInput class
 using the given normalization form.
* `NormalizingCharacterInput(String str)`<br>
  Initializes a new instance of the NormalizingCharacterInput class
 using Normalization Form C.
* `NormalizingCharacterInput(String str,
                         int index,
                         int length,
                         Normalization form)`<br>
* `NormalizingCharacterInput(String str,
                         Normalization form)`<br>

## Method Details

### GetChars
    public static List<Integer> GetChars(String str,
                     Normalization form)
### GetChars
    public static List<Integer> GetChars(ICharacterInput str,
                     Normalization form)
### IsNormalized
    public static boolean IsNormalized(ICharacterInput chars,
                   Normalization form)
### IsNormalized
    public static boolean IsNormalized(String str,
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

