# com.upokecenter.util.DataUtilities

    public final class DataUtilities extends Object

## Methods

* `static int CodePointAt(String str,
           int index)`<br>
* `static int CodePointAt(String str,
           int index,
           int surrogateBehavior)`<br>
* `static int CodePointBefore(String str,
               int index)`<br>
* `static int CodePointBefore(String str,
               int index,
               int surrogateBehavior)`<br>
* `static int CodePointCompare(String strA,
                String strB)`<br>
* `static byte[] GetUtf8Bytes(String str,
            boolean replace)`<br>
* `static byte[] GetUtf8Bytes(String str,
            boolean replace,
            boolean lenientLineBreaks)`<br>
* `static long GetUtf8Length(String str,
             boolean replace)`<br>
* `static String GetUtf8String(byte[] bytes,
             boolean replace)`<br>
* `static String GetUtf8String(byte[] bytes,
             int offset,
             int bytesCount,
             boolean replace)`<br>
* `static int ReadUtf8(InputStream stream,
        int bytesCount,
        StringBuilder builder,
        boolean replace)`<br>
* `static int ReadUtf8FromBytes(byte[] data,
                 int offset,
                 int bytesCount,
                 StringBuilder builder,
                 boolean replace)`<br>
* `static String ReadUtf8ToString(InputStream stream)`<br>
* `static String ReadUtf8ToString(InputStream stream,
                int bytesCount,
                boolean replace)`<br>
* `static String ToLowerCaseAscii(String str)`<br>
* `static int WriteUtf8(String str,
         int offset,
         int length,
         OutputStream stream,
         boolean replace)`<br>
* `static int WriteUtf8(String str,
         int offset,
         int length,
         OutputStream stream,
         boolean replace,
         boolean lenientLineBreaks)`<br>
* `static int WriteUtf8(String str,
         OutputStream stream,
         boolean replace)`<br>

## Method Details

### GetUtf8String
    public static String GetUtf8String(byte[] bytes, boolean replace)
### GetUtf8String
    public static String GetUtf8String(byte[] bytes, int offset, int bytesCount, boolean replace)
### GetUtf8Bytes
    public static byte[] GetUtf8Bytes(String str, boolean replace)
### GetUtf8Bytes
    public static byte[] GetUtf8Bytes(String str, boolean replace, boolean lenientLineBreaks)
### GetUtf8Length
    public static long GetUtf8Length(String str, boolean replace)
### CodePointBefore
    public static int CodePointBefore(String str, int index)
### CodePointBefore
    public static int CodePointBefore(String str, int index, int surrogateBehavior)
### CodePointAt
    public static int CodePointAt(String str, int index)
### CodePointAt
    public static int CodePointAt(String str, int index, int surrogateBehavior)
### ToLowerCaseAscii
    public static String ToLowerCaseAscii(String str)
### CodePointCompare
    public static int CodePointCompare(String strA, String strB)
### WriteUtf8
    public static int WriteUtf8(String str, int offset, int length, OutputStream stream, boolean replace) throws IOException

**Throws:**

* <code>IOException</code>

### WriteUtf8
    public static int WriteUtf8(String str, int offset, int length, OutputStream stream, boolean replace, boolean lenientLineBreaks) throws IOException

**Throws:**

* <code>IOException</code>

### WriteUtf8
    public static int WriteUtf8(String str, OutputStream stream, boolean replace) throws IOException

**Throws:**

* <code>IOException</code>

### ReadUtf8FromBytes
    public static int ReadUtf8FromBytes(byte[] data, int offset, int bytesCount, StringBuilder builder, boolean replace)
### ReadUtf8ToString
    public static String ReadUtf8ToString(InputStream stream) throws IOException

**Throws:**

* <code>IOException</code>

### ReadUtf8ToString
    public static String ReadUtf8ToString(InputStream stream, int bytesCount, boolean replace) throws IOException

**Throws:**

* <code>IOException</code>

### ReadUtf8
    public static int ReadUtf8(InputStream stream, int bytesCount, StringBuilder builder, boolean replace) throws IOException

**Throws:**

* <code>IOException</code>
