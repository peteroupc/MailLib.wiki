# com.upokecenter.text.Normalization

    public enum Normalization extends java.lang.Enum<Normalization>

Represents a Unicode normalization form.
## Enum Constants

* `NFC`<br>
  Normalization form C: canonical decomposition followed by canonical
 composition.
* `NFD`<br>
  Normalization form D: canonical decomposition.
* `NFKC`<br>
  Normalization form KC: compatibility decomposition followed by
 canonical composition.
* `NFKD`<br>
  Normalization form KD: compatibility decomposition.

## Methods

* `static Normalization valueOf(java.lang.String name)`<br>
* `static Normalization[] values()`<br>

## Enum Constant Details

### NFC
    public static final Normalization NFC
Normalization form C: canonical decomposition followed by canonical
 composition.
### NFD
    public static final Normalization NFD
Normalization form D: canonical decomposition.
### NFKC
    public static final Normalization NFKC
Normalization form KC: compatibility decomposition followed by
 canonical composition.
### NFKD
    public static final Normalization NFKD
Normalization form KD: compatibility decomposition.
## Method Details

### values
    public static Normalization[] values()
### valueOf
    public static Normalization valueOf(java.lang.String name)
