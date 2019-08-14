So far I've prioritized implementing tools I actually want to use on a regular basis. I have a long backlog of other tools I'd like to implement at some point, but if you have a request, [let me know](https://github.com/mrozekma/ninja/issues/new?labels=tool-idea).

# Reversible tools

Many tools are internally referred to as "reversible tools". These tools have a boolean toggle (often called "Direction") that swaps the direction the tool operates in, and swaps the corresponding input/output. For example, the AES tool can either encrypt or decrypt. When encrypting, one of the inputs is called "Plaintext" and the output is called "Ciphertext"; when decrypting, these swap. When documented below, these reversible fields will have direction `in/out`.

# Field types

![](images/types.png)

The following types are supported in Ninja:

* **String**: Represented by a text field
* **Number**: Represented by a text field with plus/minus buttons. If the field has bounds, ctrl+clicking the plus/minus buttons will set the number to its max/min, respectively.
* **Boolean**: Represented by a toggle switch. The text next to the switch describes the current value, and toggling it will also change the text. For example, if the text currently says "encrypt", the tool is currently encrypting its input; toggling it will change the text to "decrypt".
* **Enum**: Represented by a dropdown list. These values are essentially strings, but limited to certain values.
* **Bytes**: Represented by a [list of bytes](#bytes).
* **Arrays**: Strings, numbers, booleans, and enums can all come in array form. These are represented the same as the base type, but with a small index selector next to the field's abbreviated name.

If you connect an output of one type to an input of a different type, Ninja will do its best to convert it. Conversion rules are as follows:

| To | From | Description
|---|---|---
| String | Boolean | Either `'true'` or `'false'` |
| String | Number | A string containing the decimal form of the number |
| Boolean | String | True if the string is `true` or `yes` (case-insensitively); false otherwise |
| Boolean | Number | True if the number is non-zero |
| Number | String | Parse the string as a decimal number |
| Number | Boolean | 1 if true, 0 if false |

Enums are treated as strings, but when converting to a enum the value must be one of the enum's members.
When a non-array is converted to an array, it's boxed to a single-element array.
When an array is converted to a non-array, the first element is used.

## Bytes

Most field types have editors that will be familiar to users, but the bytes editor warrants additional explanation. Each byte is indicated by a grey box with two hex digits in the middle and, if the byte is printable, a small character in the lower-right. Every four bytes the shade of grey varies.

The currently selected byte is colored red. If you press a hex digit (0-9, a-f), you will insert a new byte before the current selection. This new byte will be colored black, and the second digit will be a `?`. Pressing the second digit will complete the new byte.

The following keys are supported, and do what you'd expect: arrows, ctrl+arrows, home/end, ctrl+home/end, page up/down, backspace, delete, ctrl+a, ctrl+c, ctrl+x, ctrl+v, escape. When cutting/copying, bytes will be stored on the clipboard as `4589616d...`. When pasting, data on the clipboard should have a similar structure, although Ninja will strip out common spacer characters like whitespace, colons, and dashes.

# Existing Tools

## Text

### Encode/Decode

```ts
(str: string, dir: true, encoding: 'ascii' | 'utf8' | ...): bytes
(encoded: bytes, dir: false, encoding: 'ascii' | 'utf8' | ...): string
```

Convert between an encoded string and raw bytes. Note that there are some unusual encodings provided here, like 'hex' to parse a hex string.

| Field | Direction | Type | Description |
|---|---|---|---|
| str | in/out | string | Character string |
| dir | in | boolean | True if encoding a string to bytes; false if decoding a byte array to a string |
| encoding | in | enum | Character encoding scheme |
| enc | in/out | bytes | Encoded string |

### Split

```ts
(in: string, on: string): string[]
```

Split a string on a separator and output the parts.

| Field | Direction | Type | Description |
|---|---|---|---|
| in | in | string | Input string |
| on | in | string | Separator character
| out | out | string[] | The parts from `in`

### Regex

```ts
(in: string, pat: string): string[]
```

Parse a string using a regular expression and output the capture groups.

| Field | Direction | Type | Description |
|---|---|---|---|
| in | in | string | Input string |
| pat | in | string | Regular expression
| out | out | string[] | The capture groups specified in `pat` and matched from `in`

### Template

```ts
(expr: string, args...: string[]): string
```

Return the input string with variables filled in. The variables are either of the form `$foo` or `${foo}`; these will automatically become string inputs to the tool. For example, the expression `https://www.${site}.com/$page` will result in a tool with two string inputs, `$site` and `$page`. Setting these to `google` and `search` respectively will result in the output `https://www.google.com/search`.

| Field | Direction | Type | Description |
|---|---|---|---|
| expr | in | string | String template to fill in
| out | out | string | Interpolated string

### Base64

```ts
(data: bytes, dir: true): string
(enc: string, dir: false): bytes
```

Convert between raw bytes and a Base64-encoded string.

| Field | Direction | Type | Description |
|---|---|---|---|
| data | in/out | bytes | Raw bytes |
| dir | in | boolean | True if encoding to Base64; false if decoding from Base64 |
| enc | in/out | string | Base64-encoded string |

### JSON display

```ts
(str: string): void
```

Pretty-print the provided JSON string. This includes the ability to toggle individual object/array element visibility.

| Field | Direction | Type | Description |
|---|---|---|---|
| str | in | string | JSON string to pretty-print |

## Array

### Slice

```ts
(type: 'bytes', inp: bytes, etyp: 'Index', start: number, end: number): bytes
(type: 'bytes', inp: bytes, etyp: 'Length', start: number, len: number): bytes
(type: 'string[]', inp: string[], etyp: 'Index', start: number, end: number): string[]
(type: 'string[]', inp: string[], etyp: 'Length', start: number, len: number): string[]
(type: 'number[]', inp: number[], etyp: 'Index', start: number, end: number): number[]
(type: 'number[]', inp: number[], etyp: 'Length', start: number, len: number): number[]
(type: 'boolean[]', inp: boolean[], etyp: 'Index', start: number, end: number): boolean[]
(type: 'boolean[]', inp: boolean[], etyp: 'Length', start: number, len: number): boolean[]
```

Extract part of an array. There are no restrictions on start/end values, but crazy choices will lead to an empty output array.

Note that while this will always output an array, you can connect the output to something expecting a primitive as long as the desired element is first in the array.

| Field | Direction | Type | Description |
|---|---|---|---|
| type | in | enum | Type of `inp` |
| inp | in | varies | Input array |
| etyp | in | enum | `Index` if slicing from offset `start` to offset `end`. `Length` if slicing `len` bytes starting at offset `start`
| start | in | number | Start offset (inclusive) |
| end | in | number | End offset (inclusive). Only available if `etyp` is `Index` |
| len | in | number | Output length. Only available if `etyp` is `Length` |
| out | out | varies | Output array |

### Read Number

```ts
(buf: bytes, off: number, size: 'int8' | 'uint8' | ...): number
```

Read a number from within a byte array.

| Field | Direction | Type | Description |
|---|---|---|---|
| buf | in | bytes | Input bytes containing the number |
| off | in | number | Offset containing the first byte of the number |
| size | in | enum | The number's format. See the following table for more information |
| out | out | number | The read number |

`size` can be one of the following values:

| `size` | Length (bits) | Signed? | Endianness |
|---|---|---|---|
| int8 | 8 | Signed | N/A
| uint8 | 8 | Unsigned | N/A
| beint16 | 16 | Signed | Big-Endian |
| leint16 | 16 | Signed | Little-Endian |
| beuint16 | 16 | Unsigned | Big-Endian |
| leuint16 | 16 | Unsigned | Little-Endian |
| beint32 | 32 | Signed | Big-Endian |
| leint32 | 32 | Signed | Little-Endian |
| beuint32 | 32 | Unsigned | Big-Endian |
| leuint32 | 32 | Unsigned | Little-Endian |

## Crypto

### AES

```ts
(pt: bytes, dir: true, mode: 'ECB', pad: 'None' | 'PKCS7' | ..., key: bytes): bytes
(pt: bytes, dir: true, mode: 'CBC', pad: 'None' | 'PKCS7' | ..., key: bytes, iv: bytes): bytes
(pt: bytes, dir: true, mode: 'CFB' | 'OFB' | 'CTR', key: bytes, iv: bytes): bytes
(pt: bytes, dir: true, mode: 'GCM', pad: 'None' | 'PKCS7' | ..., key: bytes, iv: bytes, aad: bytes): [ bytes, bytes ]
(ct: bytes, dir: false, mode: 'ECB', pad: 'None' | 'PKCS7' | ..., key: bytes): bytes
(ct: bytes, dir: false, mode: 'CBC', pad: 'None' | 'PKCS7' | ..., key: bytes, iv: bytes): bytes
(ct: bytes, dir: false, mode: 'CFB' | 'OFB' | 'CTR', key: bytes, iv: bytes): bytes
(ct: bytes, dir: false, mode: 'GCM', pad: 'None' | 'PKCS7' | ..., key: bytes, iv: bytes, aad: bytes, tag: bytes): bytes
```

Encrypt/decrypt a message with [AES](https://en.wikipedia.org/wiki/Advanced_Encryption_Standard).

| Field | Direction | Type | Description |
|---|---|---|---|
| pt | in/out | bytes | Plaintext |
| dir | in | boolean | True if encrypting; false if decrypting |
| mode | in | enum | [Block cipher mode](https://en.wikipedia.org/wiki/Block_cipher_mode_of_operation) |
| pad | in | enum | [Padding mode](https://en.wikipedia.org/wiki/Padding_(cryptography)). This is only applicable to some block cipher modes |
| key | in | bytes | Encryption key |
| iv | in | bytes | [Initialization vector](https://en.wikipedia.org/wiki/Initialization_vector). This is only applicable to some block cipher modes |
| aad | in | bytes | Additional Authenticated Data. This is only applicable in GCM mode |
| ct | in/out | bytes | Ciphertext |
| tag | in/out | bytes | Authentication tag. This is only applicable in GCM mode |

### DES

```ts
(pt: bytes, dir: true, mode: 'ECB', pad: 'None' | 'PKCS7' | ..., key: bytes): bytes
(pt: bytes, dir: true, mode: 'CBC', pad: 'None' | 'PKCS7' | ..., key: bytes, iv: bytes): bytes
(ct: bytes, dir: false, mode: 'ECB', pad: 'None' | 'PKCS7' | ..., key: bytes): bytes
(ct: bytes, dir: false, mode: 'CBC', pad: 'None' | 'PKCS7' | ..., key: bytes, iv: bytes): bytes
```

Encrypt/decrypt a message with [DES](https://en.wikipedia.org/wiki/Data_Encryption_Standard).

| Field | Direction | Type | Description |
|---|---|---|---|
| pt | in/out | bytes | Plaintext |
| dir | in | boolean | True if encrypting; false if decrypting |
| mode | in | enum | [Block cipher mode](https://en.wikipedia.org/wiki/Block_cipher_mode_of_operation) |
| pad | in | enum | [Padding mode](https://en.wikipedia.org/wiki/Padding_(cryptography)) |
| key | in | bytes | Encryption key |
| iv | in | bytes | [Initialization vector](https://en.wikipedia.org/wiki/Initialization_vector). This is only applicable in CBC mode |
| ct | in/out | bytes | Ciphertext |

### SHA

```ts
(msg: bytes, alg: 'SHA-1' | 'SHA-256' | ...): bytes
```

Hash a message with [SHA](https://en.wikipedia.org/wiki/Secure_Hash_Algorithm).

| Field | Direction | Type | Description |
|---|---|---|---|
| msg | in | bytes | Message to sign |
| alg | in | enum | SHA algorithm/variant to use |
| hash | out | bytes | Output hash |

### MD5

```ts
(msg: bytes): bytes
```

Hash a message with [MD5](https://en.wikipedia.org/wiki/MD5).

| Field | Direction | Type | Description |
|---|---|---|---|
| msg | in | bytes | Message to sign |
| hash | out | bytes | Output hash |

### HMAC

```ts
(msg: bytes, alg: 'SHA-1' | 'SHA-256' | 'MD5', key: bytes): bytes
```

Hash/sign a message with [HMAC](https://en.wikipedia.org/wiki/HMAC).

| Field | Direction | Type | Description |
|---|---|---|---|
| msg | in | bytes | Message to sign |
| alg | in | enum | Hash function to use |
| key | in | bytes | Signing key |
| hash | out | bytes | Output hash |

### Caesar shift

```ts
(pt: bytes, dir: true, key: number): bytes
(ct: bytes, dir: false, key: number): bytes
```

Shift letters in a string using a [Caesar cipher](https://en.wikipedia.org/wiki/Caesar_cipher).

| Field | Direction | Type | Description |
|---|---|---|---|
| pt | in/out | bytes | Plaintext |
| dir | in | boolean | True to shift the letters forward (encrypt), false to shift them backwards (decrypt) |
| key | in | number | Number of places to shift letters in the alphabet. 0-25 |
| ct | in/out | bytes | Ciphertext |

## Math

### Calc

```ts
(expr: string, args...: number[]): number
```

Calculate a simple algebraic expression (addition, subtraction, multiplication, division). The expression can contain variables beginning with `$`; these will automatically become numeric inputs to the tool. For example, the expression `($foo * 2) + $bar` will result in a tool with two number inputs, `$foo` and `$bar`. Setting these to `3` and `4` respectively will result in an output of `10`.

| Field | Direction | Type | Description |
|---|---|---|---|
| expr | in | string | Algebraic expression to compute
| out | out | number | Result of the expression

## Assert

### Assert equal

```ts
(type: 'string', in1: string, in2: string): boolean
(type: 'number', in1: number, in2: number): boolean
(type: 'boolean', in1: boolean, in2: boolean): boolean
(type: 'bytes', in1: bytes, in2: bytes): boolean
(type: 'string[]', in1: string[], in2: string[]): boolean
(type: 'number[]', in1: number[], in2: number[]): boolean
(type: 'boolean[]', in1: boolean[], in2: boolean[]): boolean
```

Compare two inputs and return if they are equal. Note that despite the word "assert", this just outputs a boolean; it's not an error if the inputs don't compare equally, it's just a false return value.

| Field | Direction | Type | Description |
|---|---|---|---|
| type | in | enum | Type of the inputs |
| in1 | in | varies | First input to compare |
| in2 | in | varies | Second input to compare |
| eq | out | boolean | True if the inputs are equal; false if not |
