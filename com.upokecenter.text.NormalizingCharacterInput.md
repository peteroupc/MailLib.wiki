# com.upokecenter.text.NormalizingCharacterInput

    public final class NormalizingCharacterInput extends java.lang.Object implements ICharacterInput

Implements the Unicode normalization algorithm and contains methods
 and functionality to test and convert Unicode strings for Unicode
 normalization.
## Methods

* `NormalizingCharacterInput(ICharacterInput input)`<br>
  Initializes a new instance of the NormalizingCharacterInput class
 using Normalization Form C.
* `NormalizingCharacterInput(ICharacterInput stream,
                         Normalization form)`<br>
* `NormalizingCharacterInput(java.util.List<java.lang.Integer> characterList)`<br>
  Initializes a new instance of the NormalizingCharacterInput class
 using Normalization Form C.
* `NormalizingCharacterInput(java.util.List<java.lang.Integer> characterList,
                         Normalization form)`<br>
  Initializes a new instance of the NormalizingCharacterInput class
 using the given normalization form.
* `NormalizingCharacterInput(java.lang.String str)`<br>
  Initializes a new instance of the NormalizingCharacterInput class
 using Normalization Form C.
* `NormalizingCharacterInput(java.lang.String str,
                         int index,
                         int length,
                         Normalization form)`<br>
* `NormalizingCharacterInput(java.lang.String str,
                         Normalization form)`<br>
* `static java.util.List<java.lang.Integer> GetChars(ICharacterInput str,
        Normalization form)`<br>
* `static java.util.List<java.lang.Integer> GetChars(java.lang.String str,
        Normalization form)`<br>
* `static boolean IsNormalized(ICharacterInput chars,
            Normalization form)`<br>
* `static boolean IsNormalized(java.util.List<java.lang.Integer> charList,
            Normalization form)`<br>
* `static boolean IsNormalized(java.lang.String str,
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
* `NormalizingCharacterInput(java.util.List<java.lang.Integer> characterList)`<br>
  Initializes a new instance of the NormalizingCharacterInput class
 using Normalization Form C.
* `NormalizingCharacterInput(java.util.List<java.lang.Integer> characterList,
                         Normalization form)`<br>
  Initializes a new instance of the NormalizingCharacterInput class
 using the given normalization form.
* `NormalizingCharacterInput(java.lang.String str)`<br>
  Initializes a new instance of the NormalizingCharacterInput class
 using Normalization Form C.
* `NormalizingCharacterInput(java.lang.String str,
                         int index,
                         int length,
                         Normalization form)`<br>
* `NormalizingCharacterInput(java.lang.String str,
                         Normalization form)`<br>

## Method Details

### GetChars
    public static java.util.List<java.lang.Integer> GetChars(java.lang.String str,
                                         Normalization form)
### GetChars
    public static java.util.List<java.lang.Integer> GetChars(ICharacterInput str,
                                         Normalization form)
### IsNormalized
    public static boolean IsNormalized(ICharacterInput chars,
                   Normalization form)
### IsNormalized
    public static boolean IsNormalized(java.lang.String str,
                   Normalization form)
### IsNormalized
    public static boolean IsNormalized(java.util.List<java.lang.Integer> charList,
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

