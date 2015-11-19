# com.upokecenter.text.NormalizingCharacterInput

    public final class NormalizingCharacterInput extends java.lang.Object implements ICharacterInput

<p>A character input class that implements the Unicode normalization
 algorithm and contains methods and functionality to test and convert
 text strings for normalization. This is similar to the Normalizer
 class, except it implements the ICharacterInput interface.</p>
 <p>NOTICE: While this class's source code is in the public domain,
 the class uses an class, called NormalizationData, that
 includes data derived from the Unicode Character Database. In case
 doing so is required, the permission notice for the Unicode Character
 Database is given here:</p> <p>COPYRIGHT AND PERMISSION NOTICE</p>
 <p>Copyright (c) 1991-2014 Unicode, Inc. All rights reserved.
 Distributed under the Terms of Use in
 http://www.unicode.org/copyright.html.</p> <p>Permission is hereby
 granted, free of charge, to any person obtaining a copy of the
 Unicode data files and any associated documentation (the "Data
 Files") or Unicode software and any associated documentation (the
 "Software") to deal in the Data Files or Software without
 restriction, including without limitation the rights to use, copy,
 modify, merge, publish, distribute, and/or sell copies of the Data
 Files or Software, and to permit persons to whom the Data Files or
 Software are furnished to do so, provided that (a) this copyright and
 permission notice appear with all copies of the Data Files or
 Software, (b) this copyright and permission notice appear in
 associated documentation, and (c) there is clear notice in each
 modified Data File or in the Software as well as in the documentation
 associated with the Data File(s) or Software that the data or
 software has been modified.</p> <p>THE DATA FILES AND SOFTWARE ARE
 PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED,
 INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
 FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT OF THIRD PARTY
 RIGHTS. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR HOLDERS INCLUDED IN
 THIS NOTICE BE LIABLE FOR ANY CLAIM, OR ANY SPECIAL INDIRECT OR
 CONSEQUENTIAL DAMAGES, OR ANY DAMAGES WHATSOEVER RESULTING FROM LOSS
 OF USE, DATA OR PROFITS, WHETHER IN AN ACTION OF CONTRACT, NEGLIGENCE
 OR OTHER TORTIOUS ACTION, ARISING OUT OF OR IN CONNECTION WITH THE
 USE OR PERFORMANCE OF THE DATA FILES OR SOFTWARE.</p> <p>Except as
 contained in this notice, the name of a copyright holder shall not be
 used in advertising or otherwise to promote the sale, use or other
 dealings in these Data Files or Software without prior written
 authorization of the copyright holder.</p>
## Methods

* `NormalizingCharacterInput(ICharacterInput input)`<br>
 Initializes a new instance of the NormalizingCharacterInput class using
 Normalization Form C.
* `NormalizingCharacterInput(ICharacterInput stream,
                         Normalization form)`<br>
 Initializes a new instance of the NormalizingCharacterInput class.
* `NormalizingCharacterInput(java.util.List<java.lang.Integer> characterList)`<br>
 Initializes a new instance of the NormalizingCharacterInput class using
 Normalization Form C.
* `NormalizingCharacterInput(java.util.List<java.lang.Integer> characterList,
                         Normalization form)`<br>
 Initializes a new instance of the NormalizingCharacterInput class using the
 given normalization form.
* `NormalizingCharacterInput(java.lang.String str)`<br>
 Initializes a new instance of the NormalizingCharacterInput class using
 Normalization Form C.
* `NormalizingCharacterInput(java.lang.String str,
                         int index,
                         int length,
                         Normalization form)`<br>
 Initializes a new instance of the NormalizingCharacterInput class.
* `NormalizingCharacterInput(java.lang.String str,
                         Normalization form)`<br>
 Initializes a new instance of the NormalizingCharacterInput class.
* `static java.util.List<java.lang.Integer> GetChars(ICharacterInput str,
        Normalization form)`<br>
 Not documented yet.
* `static java.util.List<java.lang.Integer> GetChars(java.lang.String str,
        Normalization form)`<br>
 Not documented yet.
* `static boolean IsNormalized(ICharacterInput chars,
            Normalization form)`<br>
 Not documented yet.
* `static boolean IsNormalized(java.util.List<java.lang.Integer> charList,
            Normalization form)`<br>
 Determines whether the given list of characters is in the given Unicode
 normalization form.
* `static boolean IsNormalized(java.lang.String str,
            Normalization form)`<br>
 Determines whether the given string is in the given Unicode normalization
 form.
* `static java.lang.String Normalize(java.lang.String str,
         Normalization form)`<br>
 Converts a string to the given Unicode normalization form.
* `int Read(int[] chars,
    int index,
    int length)`<br>
 Not documented yet.
* `int ReadChar()`<br>
 Not documented yet.

## Constructors

* `NormalizingCharacterInput(ICharacterInput input)`<br>
 Initializes a new instance of the NormalizingCharacterInput class using
 Normalization Form C.
* `NormalizingCharacterInput(ICharacterInput stream,
                         Normalization form)`<br>
 Initializes a new instance of the NormalizingCharacterInput class.
* `NormalizingCharacterInput(java.util.List<java.lang.Integer> characterList)`<br>
 Initializes a new instance of the NormalizingCharacterInput class using
 Normalization Form C.
* `NormalizingCharacterInput(java.util.List<java.lang.Integer> characterList,
                         Normalization form)`<br>
 Initializes a new instance of the NormalizingCharacterInput class using the
 given normalization form.
* `NormalizingCharacterInput(java.lang.String str)`<br>
 Initializes a new instance of the NormalizingCharacterInput class using
 Normalization Form C.
* `NormalizingCharacterInput(java.lang.String str,
                         int index,
                         int length,
                         Normalization form)`<br>
 Initializes a new instance of the NormalizingCharacterInput class.
* `NormalizingCharacterInput(java.lang.String str,
                         Normalization form)`<br>
 Initializes a new instance of the NormalizingCharacterInput class.

## Method Details

### NormalizingCharacterInput
    public NormalizingCharacterInput(java.util.List<java.lang.Integer> characterList)
Initializes a new instance of the NormalizingCharacterInput class using
 Normalization Form C.

**Parameters:**

* <code>characterList</code> - An List object.

### NormalizingCharacterInput
    public NormalizingCharacterInput(java.lang.String str)
Initializes a new instance of the NormalizingCharacterInput class using
 Normalization Form C.

**Parameters:**

* <code>str</code> - A string object.

### NormalizingCharacterInput
    public NormalizingCharacterInput(ICharacterInput input)
Initializes a new instance of the NormalizingCharacterInput class using
 Normalization Form C.

**Parameters:**

* <code>input</code> - An ICharacterInput object.

### NormalizingCharacterInput
    public NormalizingCharacterInput(java.util.List<java.lang.Integer> characterList, Normalization form)
Initializes a new instance of the NormalizingCharacterInput class using the
 given normalization form.

**Parameters:**

* <code>characterList</code> - An List object.

* <code>form</code> - A Normalization object.

**Throws:**

* <code>java.lang.NullPointerException</code> - The parameter <code>characterList</code> is null.

### NormalizingCharacterInput
    public NormalizingCharacterInput(java.lang.String str, int index, int length, Normalization form)
Initializes a new instance of the NormalizingCharacterInput class. Uses a
 portion of a string as the input.

**Parameters:**

* <code>str</code> - A string object.

* <code>index</code> - A 32-bit signed integer.

* <code>length</code> - A 32-bit signed integer. (2).

* <code>form</code> - A Normalization object.

### NormalizingCharacterInput
    public NormalizingCharacterInput(java.lang.String str, Normalization form)
Initializes a new instance of the NormalizingCharacterInput class.

**Parameters:**

* <code>str</code> - A string object.

* <code>form</code> - A Normalization object.

### NormalizingCharacterInput
    public NormalizingCharacterInput(ICharacterInput stream, Normalization form)
Initializes a new instance of the NormalizingCharacterInput class.

**Parameters:**

* <code>stream</code> - An ICharacterInput object.

* <code>form</code> - A Normalization object.

**Throws:**

* <code>java.lang.NullPointerException</code> - The parameter <code>stream</code> is null.

### GetChars
    public static java.util.List<java.lang.Integer> GetChars(java.lang.String str, Normalization form)
Not documented yet.

**Parameters:**

* <code>str</code> - A string object.

* <code>form</code> - A Normalization object.

**Returns:**

* A list of Unicode characters.

**Throws:**

* <code>java.lang.NullPointerException</code> - The parameter <code>str</code> is null.

### GetChars
    public static java.util.List<java.lang.Integer> GetChars(ICharacterInput str, Normalization form)
Not documented yet.

**Parameters:**

* <code>str</code> - An ICharacterInput object.

* <code>form</code> - A Normalization object.

**Returns:**

* A list of Unicode characters.

**Throws:**

* <code>java.lang.NullPointerException</code> - The parameter <code>str</code> is null.

### IsNormalized
    public static boolean IsNormalized(ICharacterInput chars, Normalization form)
Not documented yet.

**Parameters:**

* <code>chars</code> - An ICharacterInput object.

* <code>form</code> - A Normalization object.

**Returns:**

* A Boolean object.

### Normalize
    public static java.lang.String Normalize(java.lang.String str, Normalization form)
Converts a string to the given Unicode normalization form.

**Parameters:**

* <code>str</code> - An arbitrary string.

* <code>form</code> - The Unicode normalization form to convert to.

**Returns:**

* The parameter <code>str</code> converted to the given normalization form.

**Throws:**

* <code>java.lang.NullPointerException</code> - The parameter <code>str</code> is null.

### IsNormalized
    public static boolean IsNormalized(java.lang.String str, Normalization form)
Determines whether the given string is in the given Unicode normalization
 form.

**Parameters:**

* <code>str</code> - An arbitrary string.

* <code>form</code> - A Normalization object.

**Returns:**

* True if the given string is in the given Unicode normalization form;
 otherwise, false.

### IsNormalized
    public static boolean IsNormalized(java.util.List<java.lang.Integer> charList, Normalization form)
Determines whether the given list of characters is in the given Unicode
 normalization form.

**Parameters:**

* <code>charList</code> - An List object.

* <code>form</code> - A Normalization object.

**Returns:**

* True if the given list of characters is in the given Unicode
 normalization form; otherwise, false.

**Throws:**

* <code>java.lang.NullPointerException</code> - The parameter <code>charList</code> is null.

### ReadChar
    public int ReadChar()
Not documented yet.

**Specified by:**

* <code>ReadChar</code>&nbsp;in interface&nbsp;<code>ICharacterInput</code>

**Returns:**

* A 32-bit signed integer.

### Read
    public int Read(int[] chars, int index, int length)
Not documented yet.

**Specified by:**

* <code>Read</code>&nbsp;in interface&nbsp;<code>ICharacterInput</code>

**Parameters:**

* <code>chars</code> - An array of 32-bit unsigned integers.

* <code>index</code> - A 32-bit signed integer. (2).

* <code>length</code> - A 32-bit signed integer. (3).

**Returns:**

* A 32-bit signed integer.

**Throws:**

* <code>java.lang.NullPointerException</code> - The parameter <code>chars</code> or "this.buffer"
 is null.
