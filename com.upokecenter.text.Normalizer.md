# com.upokecenter.text.Normalizer

    @Deprecated public final class Normalizer extends java.lang.Object

<span class='deprecatedLabel'>Deprecated.</span>&nbsp;
<div class='block'><span class='deprecationComment'>Use NormalizingCharacterInput instead; that class is much more flexible than
 Normalizer.</span></div>

## Methods

* `Normalizer(java.lang.String str,
          Normalization form)`<br>
 Deprecated.  Initializes a new instance of the Normalizer class.
* `static boolean IsNormalized(java.lang.String str,
            Normalization form)`<br>
 Deprecated.  Not documented yet.
* `static java.lang.String Normalize(java.lang.String str,
         Normalization form)`<br>
 Deprecated.  Converts a string to the given Unicode normalization form.
* `int Read(int[] chars,
    int index,
    int length)`<br>
 Deprecated.  Not documented yet.
* `int ReadChar()`<br>
 Deprecated.  Not documented yet.

## Constructors

* `Normalizer(java.lang.String str,
          Normalization form)`<br>
 Deprecated.  Initializes a new instance of the Normalizer class.

## Method Details

### Normalizer
    public Normalizer(java.lang.String str, Normalization form)
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;

**Parameters:**

* <code>str</code> - A string object.

* <code>form</code> - A Normalization object.

### Normalizer
    public Normalizer(java.lang.String str, Normalization form)
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;

**Parameters:**

* <code>str</code> - A string object.

* <code>form</code> - A Normalization object.

### Normalize
    public static java.lang.String Normalize(java.lang.String str, Normalization form)
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;

**Parameters:**

* <code>str</code> - An arbitrary string.

* <code>form</code> - The Unicode normalization form to convert to.

**Returns:**

* The parameter <code>str</code> converted to the given normalization form.

**Throws:**

* <code>java.lang.NullPointerException</code> - The parameter <code>str</code> is null.

### IsNormalized
    public static boolean IsNormalized(java.lang.String str, Normalization form)
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;

**Parameters:**

* <code>str</code> - Not documented yet.

* <code>form</code> - A Normalization object.

**Returns:**

* A Boolean object.

### ReadChar
    public int ReadChar()
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;

**Returns:**

* A 32-bit signed integer.

### Read
    public int Read(int[] chars, int index, int length)
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;

**Parameters:**

* <code>chars</code> - An array of 32-bit unsigned integers.

* <code>index</code> - A 32-bit signed integer. (2).

* <code>length</code> - A 32-bit signed integer. (3).

**Returns:**

* A 32-bit signed integer.

**Throws:**

* <code>java.lang.NullPointerException</code> - The parameter <code>chars</code> is null.
