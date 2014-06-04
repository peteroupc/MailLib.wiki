# com.upokecenter.text.Normalizer

    public final class Normalizer extends Object

<p>Implements the Unicode normalization algorithm and contains
 methods and functionality to test and convert Unicode strings for
 Unicode normalization.</p> <p>NOTICE: While this class's source
 code is in the public domain, the class uses an class, called
 NormalizationData, that includes data derived from the Unicode
 Character Database. In case doing so is required, the permission
 notice for the Unicode Character Database is given here:</p> <p>COPYRIGHT
 AND PERMISSION NOTICE</p> <p>Copyright (c) 1991-2014 Unicode,
 Inc. All rights reserved. Distributed under the Terms of Use in http://www.unicode.org/copyright.html.</p>
 <p> Permission is hereby granted, free of charge, to any person obtaining
 a copy of the Unicode data files and any associated documentation
 (the "Data Files") or Unicode software and any associated documentation
 (the "Software") to deal in the Data Files or Software without restriction,
 including without limitation the rights to use, copy, modify, merge,
 publish, distribute, and/or sell copies of the Data Files or Software,
 and to permit persons to whom the Data Files or Software are furnished
 to do so, provided that (a) this copyright and permission notice appear
 with all copies of the Data Files or Software, (b) this copyright and
 permission notice appear in associated documentation, and (c) there
 is clear notice in each modified Data File or in the Software as well
 as in the documentation associated with the Data File(s) or Software
 that the data or software has been modified.</p> <p>THE DATA FILES
 AND SOFTWARE ARE PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
 OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
 FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT OF THIRD PARTY
 RIGHTS. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR HOLDERS INCLUDED
 IN THIS NOTICE BE LIABLE FOR ANY CLAIM, OR ANY SPECIAL INDIRECT OR CONSEQUENTIAL
 DAMAGES, OR ANY DAMAGES WHATSOEVER RESULTING FROM LOSS OF USE, DATA
 OR PROFITS, WHETHER IN AN ACTION OF CONTRACT, NEGLIGENCE OR OTHER
 TORTIOUS ACTION, ARISING OUT OF OR IN CONNECTION WITH THE USE OR PERFORMANCE
 OF THE DATA FILES OR SOFTWARE.</p> <p>Except as contained in this
 notice, the name of a copyright holder shall not be used in advertising
 or otherwise to promote the sale, use or other dealings in these Data
 Files or Software without prior written authorization of the copyright
 holder.</p>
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

