# EccentricWare.Web3.DataTypes 2.1.1: API context

Public API of the package: immutable EVM and Solana value types, strict RLP and ABI codecs, EVM transaction adapters, `System.Text.Json` and EF Core converters, and utilities. .NET 10; depends on `Microsoft.EntityFrameworkCore`. NuGet id `EccentricWare.Web3.DataTypes`.

This file says what exists. It has no usage examples: each section links to the guide to read before writing code with it.

- Signatures were generated from the assembly built from tag `v2.1.0` and edited by hand since (2.1.1 changes no public signature), with `public` omitted. Members a type only inherits are not listed.
- Load only what you need: a `##` section, or for value types `Shared members` plus one `###` block. The adapters also use types from `RLP` and `ABI codec`.
- Codecs and adapters check structure; authorisation and policy are the caller's.
- The package has no RPC client, key handling, signing or signature verification.

| Section | Covers | Approx. tokens |
| --- | --- | ---: |
| `Core value types` | addresses, hashes, bytes, selectors, discriminators, signatures, 256-bit and big integers | 14k |
| `JSON converters` | `System.Text.Json` | 2k |
| `EF Core value converters` | database column mapping | 2k |
| `RLP` | RLP reading and writing | 5k |
| `ABI codec` | Solidity ABI schemas, decoding and encoding | 11k |
| `ABI EVM adapters` | transaction envelopes, nested calls, EIP-7702 | 7k |
| `Comparers` | `uint256` and `int256` comparers | 1k |
| `Utilities` | address sets, bulk search, Keccak-256 | 1k |
| `ByteUtils` | hex, Base58, Base64 and limb helpers | 3k |

## Core value types

Namespace `EccentricWare.Web3.DataTypes`. Guides: [parsing, formatting, signatures, zero-copy](../README.md#usage), [performance and safety notes](../README.md#performance--safety-notes). `docs/` has no separate guide for these types.

### Shared members

Declared by the nine value types below, with `T` standing for the type. Each type states which of these it lacks.

```csharp
bool Equals(T other)  // Returns true when `other` holds the same value of `T`.
bool Equals(object? obj)  // Returns true only when `obj` is a `T` holding the same value.
int GetHashCode()  // Returns a hash code consistent with equality, not guaranteed to be stable across processes.
static bool operator ==(T left, T right)  // Returns true when both `T` values are equal.
static bool operator !=(T left, T right)  // Returns true when the two `T` values differ.
int CompareTo(T other)  // Returns a negative, zero or positive result following the ordering of `T`.
int CompareTo(object? obj)  // Orders against a boxed `T`; `null` sorts first and other types throw `ArgumentException`.
static bool operator <(T left, T right)  // Returns true when `left` orders before `right`.
static bool operator >(T left, T right)  // Returns true when `left` orders after `right`.
static bool operator <=(T left, T right)  // Returns true when `left` orders before or equal to `right`.
static bool operator >=(T left, T right)  // Returns true when `left` orders after or equal to `right`.
static T Parse(ReadOnlySpan<char> s, IFormatProvider? provider)  // Parses characters by the text rules of `T`, ignoring `provider`; invalid text throws `FormatException`.
static bool TryParse(ReadOnlySpan<char> s, IFormatProvider? provider, out T result)  // Parses characters, ignoring `provider`; returns false with `default` in `result` when invalid.
static T Parse(string s, IFormatProvider? provider)  // Parses a string, ignoring `provider`; `null` throws `ArgumentNullException`, invalid text `FormatException`.
static bool TryParse(string? s, IFormatProvider? provider, out T result)  // Parses a string, ignoring `provider`; returns false with `default` for `null` or invalid text.
string ToString()  // Returns the default culture-invariant text form of `T`.
bool TryFormat(Span<char> destination, out int charsWritten, ReadOnlySpan<char> format = default, IFormatProvider? provider = default)  // Writes the formatted text as characters, ignoring `provider`; returns false with `charsWritten` 0 if too small.
bool TryFormat(Span<byte> utf8Destination, out int bytesWritten, ReadOnlySpan<char> format = default, IFormatProvider? provider = default)  // Writes the formatted text as UTF-8, ignoring `provider`; returns false with `bytesWritten` 0 if too small.
```

### Address

Immutable EVM (20-byte) or Solana (32-byte) address tagged with its family.

`readonly struct Address : IEquatable<Address>, IComparable<Address>, IComparable, ISpanFormattable, IFormattable, ISpanParsable<Address>, IParsable<Address>, IUtf8SpanFormattable`

- `default(Address)` equals `ZeroEvm`; a failed `TryParse` also yields it.
- Equality and hashing include the family; ordering puts EVM before Solana, then compares bytes unsigned.
- Accepted text: `0x`/`0X` plus 40 hex, bare 40 hex, or canonical Base58 (Solana); EIP-55 checksum case is not verified.
- A bare 40-character string that starts with seven `1`s and has no `0` is read as Base58 first.
- Parsers trim no whitespace; only the `ReadOnlySpan<byte>` (UTF-8) overloads strip one pair of surrounding double quotes.
- `ToString()` gives lowercase `0x` hex for EVM and Base58 for Solana.
- EVM formats: empty or `0x`, `0X`, `x`, `X`, `c`/`C` (EIP-55); `0X` and `X` uppercase the digits only, `c` and `C` are identical, and Solana ignores the format.
- An unknown EVM format throws `FormatException` from `ToString`, `TryFormat` and interpolation (before 2.1.1 `TryFormat` returned false).

Shared members: all.

```csharp
static readonly Address ZeroEvm  // EVM address of 20 zero bytes, equal to `default(Address)`.
static readonly Address ZeroSolana  // Solana address of 32 zero bytes (32 `1` characters); not equal to `ZeroEvm`.
const int EvmByteLength = 20  // EVM payload length in bytes: 20.
const int SolanaByteLength = 32  // Solana payload length in bytes: 32.
const int EvmHexLength = 40  // Hex digits in an EVM address, excluding `0x`: 40.
const int MaxBase58Length = 44  // Longest Base58 text of a 32-byte Solana address: 44 characters.
AddressType Type { get; }  // Family of this address: `Evm` or `Solana`.
int ByteLength { get; }  // Payload length in bytes: 20 for EVM, 32 for Solana.
bool IsZero { get; }  // True when every payload byte is zero, for either family.
static Address FromEvmBytes(ReadOnlySpan<byte> evmAddress20)  // Creates an EVM address from exactly 20 bytes; other lengths throw `ArgumentException`.
static Address FromSolanaBytes(ReadOnlySpan<byte> solanaPubkey32)  // Creates a Solana address from exactly 32 bytes; other lengths throw `ArgumentException`.
void WriteBytes(Span<byte> destination)  // Writes `ByteLength` raw bytes; throws `ArgumentException` if `destination` is shorter.
byte[] ToBytes()  // Returns a new array holding the `ByteLength` raw address bytes.
static Address Parse(ReadOnlySpan<char> text)  // Parses EVM hex or Solana Base58 characters, detecting the family; invalid text throws `FormatException`.
static Address Parse(string text)  // Parses an EVM hex or Solana Base58 string; `null` throws `ArgumentNullException`, invalid text `FormatException`.
static bool TryParse(ReadOnlySpan<char> text, out Address value)  // Parses EVM hex or Solana Base58 characters; returns false and `default` (EVM zero) when invalid.
static bool TryParse(string? text, out Address value)  // Parses an EVM hex or Solana Base58 string; returns false and EVM zero for `null` or invalid text.
static Address Parse(ReadOnlySpan<byte> utf8)  // Parses UTF-8 EVM hex or Base58, optionally double-quoted; invalid text throws `FormatException`.
static bool TryParse(ReadOnlySpan<byte> utf8, out Address value)  // Parses UTF-8 EVM hex or Base58, optionally double-quoted; returns false and EVM zero when invalid.
string ToString(string? format, IFormatProvider? formatProvider)  // Formats using the EVM formats above (Solana ignores it); unknown EVM format throws `FormatException`.
string ToChecksumString()  // Returns the EIP-55 mixed-case form with `0x`; a Solana address throws `InvalidOperationException`.
```

### FunctionSelector

Immutable 4-byte EVM function selector.

`readonly struct FunctionSelector : IEquatable<FunctionSelector>, IComparable<FunctionSelector>, IComparable, ISpanFormattable, IFormattable, ISpanParsable<FunctionSelector>, IParsable<FunctionSelector>, IUtf8SpanFormattable`

- `default(FunctionSelector)` equals `Zero`; ordering is by unsigned big-endian value.
- Text is exactly 8 hex digits with optional `0x`/`0X`; surrounding ASCII whitespace is trimmed and quotes are rejected.
- `ToString()` gives `0x` plus 8 lowercase hex; formats are empty or `0x`, `0X`, `x`, `X`, others throw `FormatException`, including from `TryFormat`.
- Hash codes are randomised per process, except that the zero selector hashes to 0.

Shared members: all.

```csharp
static readonly FunctionSelector Zero  // The selector `0x00000000`.
const int ByteLength = 4  // Selector length in bytes: 4.
const int HexLength = 8  // Hex digits in a selector, excluding `0x`: 8.
FunctionSelector(uint value)  // Creates a selector from its numeric value; the most significant byte is the first wire byte.
FunctionSelector(ReadOnlySpan<byte> bytes)  // Reads the first 4 bytes (extra ignored); fewer than 4 throws `ArgumentException`.
FunctionSelector(byte b0, byte b1, byte b2, byte b3)  // Creates a selector from four bytes, `b0` first on the wire.
uint Value { get; }  // Selector as an unsigned big-endian number.
int AsInt32 { get; }  // Selector bits reinterpreted as a signed `int`, possibly negative.
bool IsZero { get; }  // True when the selector is `0x00000000`.
void WriteBytes(Span<byte> destination)  // Writes 4 big-endian bytes; throws `ArgumentException` if `destination` is shorter.
static FunctionSelector FromInt32(int value)  // Creates a selector from the bit pattern of a signed `int`, the inverse of `AsInt32`.
static FunctionSelector FromCalldata(ReadOnlySpan<byte> calldata)  // Takes the first 4 bytes of binary calldata; fewer than 4 throws `ArgumentException`.
static bool TryFromCalldata(ReadOnlySpan<byte> calldata, out FunctionSelector selector)  // Takes the first 4 bytes of binary calldata; returns false and `Zero` if fewer.
static FunctionSelector FromSignature(string signature)  // Keccak-256 prefix of the string exactly as given (no canonicalisation); `null` throws `ArgumentNullException`.
static FunctionSelector FromSignature(ReadOnlySpan<char> signatureChars)  // Keccak-256 prefix of the characters' UTF-8 bytes exactly as given; spaces or parameter names change it.
static FunctionSelector FromSignature(ReadOnlySpan<byte> signatureUtf8)  // Keccak-256 prefix of the UTF-8 signature bytes exactly as given, without canonicalisation.
string ToString(string? format, IFormatProvider? formatProvider = default)  // Formats as 8 hex digits per the format (empty, `0x`, `0X`, `x`, `X`); others throw `FormatException`.
static FunctionSelector Parse(ReadOnlySpan<char> hex)  // Parses 8 hex characters, optional `0x`, ASCII whitespace trimmed; otherwise throws `FormatException`.
static FunctionSelector Parse(ReadOnlySpan<byte> utf8)  // Parses 8 UTF-8 hex digits, optional `0x`, ASCII whitespace trimmed; otherwise throws `FormatException`.
static FunctionSelector Parse(string s)  // Parses an 8-hex-digit string, optional `0x`; `null` throws `ArgumentNullException`, invalid text `FormatException`.
static bool TryParse(ReadOnlySpan<byte> utf8Hex, out FunctionSelector result)  // Parses 8 UTF-8 hex digits, optional `0x`; returns false and `Zero` when invalid.
static bool TryParse(ReadOnlySpan<char> hex, out FunctionSelector result)  // Parses 8 hex characters, optional `0x`; returns false and `Zero` when invalid.
static bool TryParse(string? hex, out FunctionSelector result)  // Parses an 8-hex-digit string, optional `0x`; returns false and `Zero` for `null` or invalid.
static bool TryParseFromCalldataHexUtf8(ReadOnlySpan<byte> calldataHexUtf8, out FunctionSelector selector)  // Reads the first 8 hex digits of UTF-8 calldata after whitespace and optional `0x`; returns false and `Zero` if fewer or invalid; later text is unchecked.
static bool IsInSortedAllowList(ReadOnlySpan<FunctionSelector> sortedAllowList, FunctionSelector selector)  // Binary-searches a list that must be ascending; an unsorted list (not checked) can give false negatives.
static int BinarySearchSorted(ReadOnlySpan<FunctionSelector> sorted, FunctionSelector value)  // Binary search of an ascending span; returns a matching index or -1, never a bitwise complement.
static bool ContainsSimd(ReadOnlySpan<FunctionSelector> haystack, FunctionSelector needle)  // Vectorised linear search for `needle`; the span need not be sorted.
static explicit operator FunctionSelector(uint value)  // Converts a numeric value to the selector with those big-endian bytes.
static explicit operator uint(FunctionSelector selector)  // Returns the selector as its unsigned big-endian number.
static explicit operator int(FunctionSelector selector)  // Returns the selector bits reinterpreted as a signed `int`.
```

### Hash32

Immutable 32-byte hash value for EVM and Solana.

`readonly struct Hash32 : IEquatable<Hash32>, IComparable<Hash32>, IComparable, ISpanFormattable, IFormattable, ISpanParsable<Hash32>, IParsable<Hash32>, IUtf8SpanFormattable`

- `default(Hash32)` equals `Zero`; ordering is unsigned, lexicographic over the big-endian bytes.
- Hex text is exactly 64 digits with optional `0x`/`0X`, surrounding whitespace trimmed (Unicode for characters, ASCII for UTF-8), no quotes.
- `ToString()` gives `0x` plus 64 lowercase hex; formats are empty or `0x`, `0X`, `x`, `X`, others throw `FormatException`, including from `TryFormat`.
- Hash codes are keyed and randomised per process.

Shared members: all except `static T Parse(string s, IFormatProvider? provider)`.

```csharp
static readonly Hash32 Zero  // The hash of 32 zero bytes.
const int ByteLength = 32  // Hash length in bytes: 32.
const int HexLength = 64  // Hex digits in a hash, excluding `0x`: 64.
Hash32(ulong mostSignificantU0, ulong u1, ulong u2, ulong leastSignificantU3)  // Creates a hash from four 64-bit limbs, most significant first (the reverse of `uint256`).
Hash32(ReadOnlySpan<byte> bigEndianBytes)  // Creates a hash from exactly 32 big-endian bytes; other lengths throw `ArgumentException`.
bool IsZero { get; }  // True when all 32 bytes are zero.
static Hash32 FromLittleEndian(ReadOnlySpan<byte> littleEndianBytes)  // Creates a hash from exactly 32 little-endian bytes, reversing them; other lengths throw `ArgumentException`.
void WriteBigEndian(Span<byte> destination)  // Writes the 32 bytes in stored (big-endian) order; a shorter `destination` throws `ArgumentException`.
void WriteLittleEndian(Span<byte> destination)  // Writes the 32 bytes in reverse order; a shorter `destination` throws `ArgumentException`.
byte[] ToBigEndianBytes()  // Returns a new 32-byte array in stored (big-endian) order.
byte[] ToLittleEndianBytes()  // Returns a new 32-byte array in reverse (little-endian) order.
static Hash32 Parse(ReadOnlySpan<char> hex)  // Parses 64 hex characters, optional `0x`; invalid text throws `FormatException`.
static Hash32 Parse(ReadOnlySpan<byte> utf8)  // Parses 64 UTF-8 hex digits (not Base58/Base64), optional `0x`; invalid throws `FormatException`.
static Hash32 ParseBase58(ReadOnlySpan<byte> utf8)  // Parses canonical Base58 UTF-8 of exactly 32 bytes; invalid text throws `FormatException`.
static Hash32 ParseBase64(ReadOnlySpan<byte> utf8)  // Parses standard or URL-safe Base64 UTF-8 of 32 bytes, padding optional; else `FormatException`.
static Hash32 Parse(string hex)  // Parses a 64-hex-digit string, optional `0x`; `null` throws `ArgumentNullException`, invalid `FormatException`.
static bool TryParse(ReadOnlySpan<char> s, out Hash32 result)  // Parses 64 hex characters, optional `0x`; returns false and `Zero` when invalid.
static bool TryParse(string? s, out Hash32 result)  // Parses a 64-hex-digit string, optional `0x`; returns false and `Zero` for `null` or invalid.
static bool TryParseHexUtf8(ReadOnlySpan<byte> utf8, out Hash32 result)  // Parses 64 UTF-8 hex digits, optional `0x`; returns false and `Zero` when invalid.
static bool TryParseBase58(ReadOnlySpan<byte> utf8, out Hash32 result)  // Parses canonical 32-byte Base58 UTF-8, ASCII whitespace trimmed; returns false and `Zero` when invalid.
static bool TryParseBase64(ReadOnlySpan<byte> utf8, out Hash32 result)  // Parses 32-byte Base64 UTF-8 (standard or URL-safe, padding optional); false and `Zero` when invalid.
static bool TryParseAuto(ReadOnlySpan<byte> utf8, out Hash32 result)  // Guesses `0x` hex, 64 hex, then Base58, then `=`-padded Base64; unpadded Base64 is never decoded as such (rejected, or misread as Base58).
static Hash32 Parse(string? s, IFormatProvider? provider)  // Parses a 64-hex-digit string, ignoring `provider`; `null` throws `ArgumentNullException`, invalid `FormatException`.
string ToString(string? format, IFormatProvider? formatProvider = default)  // Formats as 64 hex digits per the format (empty, `0x`, `0X`, `x`, `X`); others throw `FormatException`.
static int IndexOf(ReadOnlySpan<Hash32> haystack, Hash32 needle)  // Returns the index of the first element equal to `needle`, or -1.
static int CountEquals(ReadOnlySpan<Hash32> haystack, Hash32 needle)  // Returns how many elements equal `needle`.
static explicit operator Hash32(byte[] bytes)  // Converts exactly 32 big-endian bytes; `null` throws `ArgumentNullException`, other lengths `ArgumentException`.
uint256 ToUInt256()  // Reads the 32 bytes as a big-endian unsigned number.
static Hash32 FromUInt256(uint256 value)  // Creates a hash from the number's 32-byte big-endian form.
```

### HexBigInteger

Immutable signed arbitrary-size integer with hex text forms, wrapping `BigInteger`.

`readonly struct HexBigInteger : IEquatable<HexBigInteger>, IComparable<HexBigInteger>, IComparable, IFormattable, ISpanFormattable, IUtf8SpanFormattable, ISpanParsable<HexBigInteger>, IParsable<HexBigInteger>`

- `default(HexBigInteger)` is zero; ordering is numeric.
- Parsed digits are always hexadecimal, with or without `0x` (`100` is 256); a sign is optional and `0x` alone is zero.
- Every parser trims ASCII whitespace, also after the sign; only the UTF-8 methods strip quotes.
- `ToString()` gives minimal lowercase hex (`0x0`, `-0x1`); formats are empty or `0x`, `0X`, `x`, `X`, `d`/`D` (decimal), others throw `FormatException`, including from `TryFormat`.
- It declares no arithmetic operators, and every comparison (`==`, `!=`, `<`, `>`, `<=`, `>=`) against a `BigInteger` operand is ambiguous and does not compile.
- Hash codes are `BigInteger`'s: small values within `int` range hash to themselves, so chosen keys can collide in buckets.
- The character and string `Parse`/`TryParse` overloads have no digit limit.

Shared members: all.

```csharp
static readonly HexBigInteger Zero  // The value 0.
static readonly HexBigInteger One  // The value 1.
static readonly HexBigInteger MinusOne  // The value -1.
const int DefaultMaxHexDigits = 4096  // Default digit limit for the UTF-8 parsing methods: 4096, excluding sign and prefix.
HexBigInteger(BigInteger value)  // Wraps a `BigInteger`.
HexBigInteger(long value)  // Creates the value of a signed 64-bit integer.
HexBigInteger(ulong value)  // Creates the value of an unsigned 64-bit integer.
HexBigInteger(ReadOnlySpan<byte> bigEndianBytes, bool isUnsigned)  // Reads big-endian bytes as unsigned if `isUnsigned`, otherwise two's complement; empty is zero.
BigInteger Value { get; }  // The wrapped `BigInteger`.
int Sign { get; }  // -1, 0 or 1 according to the value's sign.
bool IsZero { get; }  // True when the value is zero.
bool IsNegative { get; }  // True when the value is less than zero.
int MagnitudeByteCount { get; }  // Bytes needed for the absolute value; zero reports 1.
static implicit operator HexBigInteger(BigInteger value)  // Wraps a `BigInteger` without loss.
static implicit operator BigInteger(HexBigInteger value)  // Returns the wrapped `BigInteger` without loss.
uint256 ToUInt256()  // Converts to `uint256`; negative or wider than 256 bits throws `OverflowException`.
static bool TryParseUtf8(ReadOnlySpan<byte> utf8Token, out HexBigInteger result, int maxHexDigits = 4096)  // Bounded UTF-8 hex parse; returns false for invalid or over-limit text, gives zero for bare `null`, and throws `ArgumentOutOfRangeException` for a negative limit.
static HexBigInteger ParseUtf8(ReadOnlySpan<byte> utf8Token, int maxHexDigits = 4096)  // Bounded UTF-8 hex parse; bare `null` gives zero, invalid or over-limit text throws `FormatException`.
string ToString(string? format, IFormatProvider? formatProvider)  // Formats as minimal hex or, with `d`/`D`, decimal; other formats throw `FormatException`.
```

### HexBytes

Immutable variable-length byte string with hex text forms.

`readonly struct HexBytes : IEquatable<HexBytes>, IComparable<HexBytes>, IComparable, ISpanFormattable, IFormattable, IUtf8SpanFormattable`

- `default(HexBytes)` equals `Empty`; equality is by content and ordering is unsigned lexicographic, a prefix sorting first.
- It does not implement `IParsable`/`ISpanParsable`.
- Parsers trim ASCII whitespace, strip one pair of double quotes, accept optional `0x` and left-pad an odd digit count with `0`.
- Empty text, `0x`, `""` and a `null` string passed to `TryParse` all succeed as `Empty`.
- Parsers impose no size limit.
- `ToString()` gives `0x` plus lowercase hex; formats are empty or `0x`, `0X`, `x`, `X`, others throw `FormatException`, including from `TryFormat`.
- Hash codes of values over 4096 bytes cover only the length, first 2048 and last 2048 bytes; `Empty` hashes to 0.

Shared members: all except `static T Parse(ReadOnlySpan<char> s, IFormatProvider? provider)`, `static bool TryParse(ReadOnlySpan<char> s, IFormatProvider? provider, out T result)`, `static T Parse(string s, IFormatProvider? provider)`, `static bool TryParse(string? s, IFormatProvider? provider, out T result)`.

```csharp
HexBytes(byte[] sourceBytes)  // Copies the array; `null` or empty gives `Empty`.
HexBytes(ReadOnlySpan<byte> sourceBytes)  // Copies the span's bytes; an empty span gives `Empty`.
static HexBytes Empty { get; }  // The zero-length value.
int Length { get; }  // Number of bytes.
bool IsEmpty { get; }  // True when there are no bytes.
ReadOnlySpan<byte> Span { get; }  // Read-only view of the bytes, without copying.
ReadOnlyMemory<byte> Memory { get; }  // Read-only memory over the bytes, without copying.
byte this[int index] { get; }  // Byte at `index`; out of range throws `ArgumentOutOfRangeException`.
int HexLength { get; }  // Hex digit count (twice `Length`, no `0x`); throws `OverflowException` beyond `int` range.
static HexBytes FromArrayUnsafe(byte[]? bytesUnsafe)  // Wraps the array without copying (later mutation changes this value); `null` or empty gives `Empty`.
ReadOnlySpan<byte> SliceSpan(int start, int length)  // Returns a view of `length` bytes from `start`; out of range throws `ArgumentOutOfRangeException`.
ReadOnlySpan<byte> SliceSpan(int start)  // Returns a view from `start` to the end; out of range throws `ArgumentOutOfRangeException`.
bool TryCopyTo(Span<byte> destination, out int bytesWritten)  // Copies all bytes; returns false with `bytesWritten` 0 if `destination` is too small.
byte[] ToArray()  // Returns a copy of the bytes as an array.
HexBytes Slice(int start)  // Returns a copy from `start` to the end; out of range throws `ArgumentOutOfRangeException`.
HexBytes Slice(int start, int length)  // Returns a copy of `length` bytes from `start`; out of range throws `ArgumentOutOfRangeException`.
static HexBytes Concat(HexBytes left, HexBytes right)  // Joins `left` then `right`; if one is empty, returns the other without copying.
static HexBytes operator +(HexBytes left, HexBytes right)  // Joins `left` then `right`; if one is empty, returns the other without copying.
static HexBytes Parse(ReadOnlySpan<char> hex)  // Parses hex characters, optionally quoted or `0x`; empty gives `Empty`, invalid throws `FormatException`.
static HexBytes Parse(string hex)  // Parses a hex string, odd lengths left-padded; `null` throws `ArgumentNullException`, invalid `FormatException`.
static bool TryParse(ReadOnlySpan<char> hex, out HexBytes result)  // Parses hex characters; empty (or `null` string) returns true with `Empty`; invalid returns false.
static bool TryParse(ReadOnlySpan<byte> utf8, out HexBytes value)  // Parses UTF-8 hex, optionally quoted; empty returns true with `Empty`; invalid returns false.
string ToString(string? format, IFormatProvider? formatProvider = default)  // Formats as hex per the format (empty, `0x`, `0X`, `x`, `X`); others throw `FormatException`.
static implicit operator HexBytes(byte[] bytes)  // Copies the array into a `HexBytes`; `null` gives `Empty`.
static implicit operator HexBytes(ReadOnlySpan<byte> bytes)  // Copies the span into a new `HexBytes`.
static implicit operator ReadOnlySpan<byte>(HexBytes value)  // Exposes the bytes as a read-only span without copying.
static implicit operator ReadOnlyMemory<byte>(HexBytes value)  // Exposes the bytes as read-only memory without copying.
bool TryGetFunctionSelector(out FunctionSelector selector)  // Reads the first 4 bytes as a selector; returns false and `default` if `Length` < 4.
ReadOnlySpan<byte> GetCalldataParamsSpan()  // View of the bytes after the first 4; empty when `Length` is 4 or less.
HexBytes PadToWord()  // Right-pads total length with zeros to a multiple of 32; already aligned values are returned as is.
```

### InstructionDiscriminator

Immutable 8-byte Solana (Anchor-style) instruction discriminator.

`readonly struct InstructionDiscriminator : IEquatable<InstructionDiscriminator>, IComparable<InstructionDiscriminator>, IComparable, ISpanFormattable, IFormattable, ISpanParsable<InstructionDiscriminator>, IParsable<InstructionDiscriminator>, IUtf8SpanFormattable`

- `default(InstructionDiscriminator)` equals `Zero`; ordering is by unsigned big-endian value.
- Text is exactly 16 hex digits with optional `0x`/`0X`; surrounding ASCII whitespace is trimmed and quotes are rejected.
- `ToString()` gives `0x` plus 16 lowercase hex; formats are empty or `0x`, `0X`, `x`, `X`, others throw `FormatException`, including from `TryFormat`.
- Hash codes are randomised per process, except that the zero discriminator hashes to 0.

Shared members: all.

```csharp
static readonly InstructionDiscriminator Zero  // The discriminator of 8 zero bytes.
const int ByteLength = 8  // Discriminator length in bytes: 8.
const int HexLength = 16  // Hex digits in a discriminator, excluding `0x`: 16.
InstructionDiscriminator(ulong value)  // Creates a discriminator from a number whose big-endian bytes are the 8 wire bytes.
InstructionDiscriminator(ReadOnlySpan<byte> bytes)  // Reads the first 8 bytes (extra ignored); fewer than 8 throws `ArgumentException`.
ulong Value { get; }  // The 8 bytes as an unsigned big-endian number.
bool IsZero { get; }  // True when all 8 bytes are zero.
long AsInt64 { get; }  // Bits reinterpreted as a signed `long`; signed ordering differs when the top bit is set.
static InstructionDiscriminator FromInt64(long value)  // Creates a discriminator from the bit pattern of a signed `long`, the inverse of `AsInt64`.
void WriteBytes(Span<byte> destination)  // Writes 8 big-endian bytes; throws `ArgumentException` if `destination` is shorter.
static InstructionDiscriminator FromInstructionData(ReadOnlySpan<byte> instructionData)  // Takes the first 8 bytes of instruction data; fewer than 8 throws `ArgumentException`.
static bool TryFromInstructionData(ReadOnlySpan<byte> instructionData, out InstructionDiscriminator discriminator)  // Takes the first 8 bytes of instruction data; returns false and `Zero` if fewer.
string ToString(string? format, IFormatProvider? formatProvider = default)  // Formats as 16 hex digits per the format (empty, `0x`, `0X`, `x`, `X`); others throw `FormatException`.
static InstructionDiscriminator Parse(ReadOnlySpan<char> hex)  // Parses 16 hex characters, optional `0x`, ASCII whitespace trimmed; otherwise throws `FormatException`.
static InstructionDiscriminator Parse(ReadOnlySpan<byte> utf8)  // Parses 16 UTF-8 hex digits, optional `0x`, ASCII whitespace trimmed; otherwise throws `FormatException`.
static InstructionDiscriminator Parse(string s)  // Parses a 16-hex-digit string, optional `0x`; `null` throws `ArgumentNullException`, invalid `FormatException`.
static bool TryParse(ReadOnlySpan<char> hex, out InstructionDiscriminator result)  // Parses 16 hex characters, optional `0x`; returns false and `Zero` when invalid.
static bool TryParse(ReadOnlySpan<byte> utf8Hex, out InstructionDiscriminator result)  // Parses 16 UTF-8 hex digits, optional `0x`; returns false and `Zero` when invalid.
static bool TryParse(string? hex, out InstructionDiscriminator result)  // Parses a 16-hex-digit string, optional `0x`; returns false and `Zero` for `null` or invalid.
```

### int256

Immutable signed two's-complement 256-bit integer, as Solidity `int256`.

`readonly struct int256 : IEquatable<int256>, IComparable<int256>, IComparable, IFormattable, ISpanFormattable, IUtf8SpanFormattable, ISpanParsable<int256>, IParsable<int256>`

- `default(int256)` is zero; ordering is signed numeric.
- Text is decimal or `0x` hex (at most 64 digits) with optional `+`/`-` and no space after the sign.
- Exactly 64 hex digits without `-` are raw two's complement; shorter hex is a positive magnitude; `0x` alone is zero.
- Parsers reject out-of-range values and trim surrounding whitespace (Unicode for characters, ASCII for UTF-8).
- `ToString()` is decimal; formats are empty or `d`/`D`, plus `0x`, `0X`, `x`, `X` (negative hex is 64-digit two's complement); others throw `FormatException`, including from `TryFormat`.
- `+`, `-`, `*`, `/` and unary `-` throw `OverflowException` out of range; there is no direct conversion to or from `uint256`.
- There is no `TryParse(string, out int256)` overload; the two-argument `TryParse` takes UTF-8 bytes only.

Shared members: all.

```csharp
static readonly int256 Zero  // The value 0.
static readonly int256 One  // The value 1.
static readonly int256 MinusOne  // The value -1.
static readonly int256 MinValue  // The minimum value, -2^255.
static readonly int256 MaxValue  // The maximum value, 2^255 - 1.
int256(long value)  // Creates the value of a signed 64-bit integer, sign-extended.
int256(ulong u0, ulong u1, ulong u2, ulong u3)  // Creates a value from raw two's-complement limbs, `u0` least significant.
int256(ReadOnlySpan<byte> bigEndianTwosComplementBytes)  // Reads 0-32 big-endian two's-complement bytes, sign-extending; more throws `ArgumentException`.
bool IsZero { get; }  // True when the value is zero.
bool IsNegative { get; }  // True when the value is less than zero.
int Sign { get; }  // -1, 0 or 1 according to the value's sign.
void WriteBigEndian(Span<byte> destination)  // Writes 32 big-endian two's-complement bytes; a shorter `destination` throws `ArgumentException`.
void WriteLittleEndian(Span<byte> destination)  // Writes 32 little-endian two's-complement bytes; a shorter `destination` throws `ArgumentException`.
byte[] ToBigEndianBytes()  // Returns a new 32-byte big-endian two's-complement array.
byte[] ToLittleEndianBytes()  // Returns a new 32-byte little-endian two's-complement array.
static int256 operator +(int256 left, int256 right)  // Checked addition; signed overflow throws `OverflowException`.
static int256 AddUnchecked(int256 left, int256 right)  // Addition that wraps modulo 2^256 on overflow.
static int256 operator -(int256 left, int256 right)  // Checked subtraction; signed overflow throws `OverflowException`.
static int256 SubtractUnchecked(int256 left, int256 right)  // Subtraction that wraps modulo 2^256 on overflow.
static int256 operator -(int256 value)  // Checked negation; negating `MinValue` throws `OverflowException`.
static int256 NegateUnchecked(int256 value)  // Two's-complement negation; `MinValue` wraps to itself.
static int256 operator *(int256 left, int256 right)  // Checked multiplication; results outside the `int256` range throw `OverflowException`.
static int256 operator /(int256 left, int256 right)  // Division truncating towards zero; zero divisor throws `DivideByZeroException`, `MinValue / -1` `OverflowException`.
static int256 operator %(int256 left, int256 right)  // Remainder with the dividend's sign; zero divisor throws `DivideByZeroException`.
static int256 operator &(int256 left, int256 right)  // Bitwise AND of the two's-complement bits.
static int256 operator |(int256 left, int256 right)  // Bitwise OR of the two's-complement bits.
static int256 operator ^(int256 left, int256 right)  // Bitwise XOR of the two's-complement bits.
static int256 operator ~(int256 value)  // Bitwise NOT of the two's-complement bits.
static int256 operator <<(int256 value, int shift)  // Left shift discarding high bits; 256 or more gives zero, negative throws `ArgumentOutOfRangeException`.
static int256 operator >>(int256 value, int shift)  // Arithmetic right shift; 256 or more gives 0 or -1, negative count throws `ArgumentOutOfRangeException`.
static implicit operator int256(long value)  // Converts a `long` without loss.
static explicit operator long(int256 value)  // Converts to `long`; out-of-range values throw `OverflowException`.
BigInteger ToBigInteger()  // Returns the signed value as a `BigInteger`.
static implicit operator BigInteger(int256 value)  // Converts to the signed `BigInteger` without loss.
static explicit operator int256(BigInteger value)  // Converts from `BigInteger`; out of `int256` range throws `OverflowException`.
static int256 Parse(string s)  // Parses a signed decimal or `0x` hex string; `null` throws `ArgumentNullException`, invalid `FormatException`.
static int256 Parse(ReadOnlySpan<char> s)  // Parses signed decimal or `0x` hex characters; invalid or out-of-range text throws `FormatException`.
static bool TryParse(ReadOnlySpan<byte> utf8, out int256 value)  // Parses UTF-8 signed decimal or `0x` hex, optionally quoted; false and zero when invalid.
static bool TryParseDecimal(string? s, out int256 result)  // Parses a signed decimal string (no hex); returns false and zero for `null` or invalid.
static bool TryParseDecimal(ReadOnlySpan<char> s, out int256 result)  // Parses signed decimal characters (no hex); returns false and zero when invalid.
string ToString(string? format, IFormatProvider? formatProvider)  // Formats as decimal (empty, `d`/`D`) or hex (`0x`, `0X`, `x`, `X`); others throw `FormatException`.
```

### Signature

Immutable container for an EVM (65-byte) or Solana (64-byte) signature; it verifies nothing.

`readonly struct Signature : IEquatable<Signature>, IComparable<Signature>, IComparable, ISpanFormattable, IFormattable, ISpanParsable<Signature>, IParsable<Signature>, IUtf8SpanFormattable`

- `default(Signature)` equals `Zero` and `ZeroEvm`.
- Equality includes family, 64-byte payload and `v`; ordering is EVM before Solana, then payload bytes, then `v`.
- `v` is stored as given and not validated, nor is low-`s`; signatures differing only in `v` encoding (0 versus 27) are unequal.
- Text is 130 hex (EVM) or 128 hex (Solana), optional `0x`, or unprefixed canonical Base58 (Solana).
- A 64-byte EIP-2098 compact ECDSA signature in hex therefore parses as Solana.
- Parsers trim surrounding ASCII whitespace; only the UTF-8 overloads strip double quotes.
- `ToString()` is `0x` lowercase hex for both families (not Base58); formats are empty or `0x`, `0X`, `x`, `X`, others throw `FormatException`, including from `TryFormat`.

Shared members: all.

```csharp
static readonly Signature Zero  // All-zero EVM signature.
const int EvmByteLength = 65  // EVM signature length in bytes: 65.
const int SolanaByteLength = 64  // Solana signature length in bytes: 64.
const int EvmHexLength = 130  // Hex digits in an EVM signature, excluding `0x`: 130.
const int SolanaHexLength = 128  // Hex digits in a Solana signature, excluding `0x`: 128.
const int SolanaMaxBase58Length = 96  // Pre-decode length cap of 96 characters; no Base58 input longer than 88 characters is ever accepted.
const int SolanaMaxBase58EncodedLength = 88  // Longest Base58 text a Solana signature encodes to: 88 characters.
SignatureType Type { get; }  // Family of this signature: `Evm` or `Solana`.
int ByteLength { get; }  // Encoded length in bytes: 65 for EVM, 64 for Solana.
int HexLength { get; }  // Hex digits excluding `0x`: 130 for EVM, 128 for Solana.
bool IsZero { get; }  // True when payload and `v` are all zero, for either family.
byte V { get; }  // Stored EVM `v` byte, unnormalised; always 0 for Solana.
Hash32 R { get; }  // First 32 payload bytes (EVM `r`) as a `Hash32`.
Hash32 S { get; }  // Payload bytes 32-63 (EVM `s`) as a `Hash32`.
static Signature ZeroEvm { get; }  // All-zero EVM signature, equal to `default(Signature)`.
static Signature ZeroSolana { get; }  // All-zero Solana signature; not equal to `ZeroEvm`.
static Signature FromEvmComponents(ReadOnlySpan<byte> r32, ReadOnlySpan<byte> s32, byte v)  // Creates an EVM signature from 32-byte `r`, 32-byte `s` and `v`; wrong lengths throw `ArgumentException`.
static Signature FromEvmBytes(ReadOnlySpan<byte> signature65)  // Creates an EVM signature from exactly 65 bytes `r`, `s`, `v`; else `ArgumentException`.
static Signature FromSolanaBytes(ReadOnlySpan<byte> signature64)  // Creates a Solana signature from exactly 64 bytes; other lengths throw `ArgumentException`.
void WriteBytes(Span<byte> destinationBytes)  // Writes `ByteLength` bytes (EVM ends with `v`); a shorter destination throws `ArgumentException`.
byte[] ToBytes()  // Returns a new array of `ByteLength` raw bytes.
void WriteR(Span<byte> destination32)  // Writes payload bytes 0-31; a destination under 32 bytes throws `ArgumentException`.
void WriteS(Span<byte> destination32)  // Writes payload bytes 32-63; a destination under 32 bytes throws `ArgumentException`.
static Signature Parse(ReadOnlySpan<char> text)  // Parses hex or Solana Base58 characters; invalid text throws `FormatException`.
static Signature Parse(ReadOnlySpan<byte> utf8)  // Parses UTF-8 hex or Solana Base58, optionally quoted; invalid text throws `FormatException`.
static bool TryParse(ReadOnlySpan<char> text, out Signature value)  // Parses hex or Solana Base58 characters; returns false and `default` when invalid.
static bool TryParse(ReadOnlySpan<byte> utf8, out Signature value)  // Parses UTF-8 hex or Solana Base58, optionally quoted; returns false and `default` when invalid.
string ToString(string? format, IFormatProvider? formatProvider = default)  // Formats as hex per the format (empty, `0x`, `0X`, `x`, `X`); others throw `FormatException`.
string ToBase58String()  // Returns canonical Base58; an EVM signature throws `InvalidOperationException`.
bool TryFormatBase58(Span<char> destination, out int charsWritten)  // Writes Base58 characters; returns false for an EVM signature or too small a destination.
bool TryFormatBase58(Span<byte> utf8Destination, out int bytesWritten)  // Writes Base58 as UTF-8 bytes; returns false for an EVM signature or too small a destination.
```

### uint256

Immutable unsigned 256-bit integer.

`readonly struct uint256 : IEquatable<uint256>, IComparable<uint256>, IComparable, IFormattable, ISpanFormattable, IUtf8SpanFormattable, ISpanParsable<uint256>, IParsable<uint256>`

- `default(uint256)` is zero; ordering is numeric.
- Text without a prefix is decimal; `0x`/`0X` text is hex of at most 64 digits, and `0x` alone is zero; signs are rejected.
- Parsers trim surrounding whitespace (Unicode for characters, ASCII for UTF-8); only the UTF-8 overloads strip double quotes.
- `ToString()` is minimal `0x` hex (`0x0` for zero); formats are empty or `0x`, `0X`, `x`, `X`, `d`/`D` (decimal), others throw `FormatException`, including from `TryFormat`.
- Negative `int`/`long` operands convert implicitly and throw `OverflowException` at run time, including in comparisons such as `x == -1`.

Shared members: all.

```csharp
static readonly uint256 Zero  // The value 0.
static readonly uint256 One  // The value 1.
static readonly uint256 MaxValue  // The maximum value, 2^256 - 1.
uint256(ulong value)  // Creates the value of an unsigned 64-bit integer.
uint256(ulong u0, ulong u1, ulong u2, ulong u3)  // Creates a value from four 64-bit limbs, `u0` least significant.
uint256(UInt128 low, UInt128 high)  // Creates a value from two 128-bit halves, low half first.
uint256(ReadOnlySpan<byte> bigEndianBytes)  // Reads 0-32 big-endian bytes, zero-extending; more than 32 throws `ArgumentException`.
bool IsZero { get; }  // True when the value is zero.
bool IsOne { get; }  // True when the value is one.
bool FitsInUlong { get; }  // True when the value is below 2^64.
bool FitsInUInt128 { get; }  // True when the value is below 2^128.
UInt128 Low128 { get; }  // Low 128 bits, silently discarding the rest.
UInt128 High128 { get; }  // High 128 bits.
ulong Low64 { get; }  // Low 64 bits, silently discarding the rest.
static uint256 FromLittleEndian(ReadOnlySpan<byte> littleEndianBytes)  // Reads 0-32 little-endian bytes, zero-extending; more than 32 throws `ArgumentException`.
void WriteBigEndian(Span<byte> destination)  // Writes 32 big-endian bytes; a shorter `destination` throws `ArgumentException`.
void WriteLittleEndian(Span<byte> destination)  // Writes 32 little-endian bytes; a shorter `destination` throws `ArgumentException`.
byte[] ToBigEndianBytes()  // Returns a new 32-byte big-endian array.
byte[] ToLittleEndianBytes()  // Returns a new 32-byte little-endian array.
byte[] ToMinimalBigEndianBytes()  // Returns big-endian bytes without leading zeros; zero gives one zero byte, not empty.
int GetByteCount()  // Number of significant bytes; 0 for zero.
static uint256 operator +(uint256 left, uint256 right)  // Checked addition; overflow throws `OverflowException`.
static uint256 AddUnchecked(uint256 left, uint256 right)  // Addition modulo 2^256.
static uint256 operator -(uint256 left, uint256 right)  // Checked subtraction; underflow throws `OverflowException`.
static uint256 SubtractUnchecked(uint256 left, uint256 right)  // Subtraction modulo 2^256.
static uint256 operator *(uint256 left, uint256 right)  // Checked multiplication; overflow throws `OverflowException`.
static uint256 MultiplyUnchecked(uint256 left, uint256 right)  // Multiplication modulo 2^256.
static uint256 operator /(uint256 left, uint256 right)  // Integer quotient; zero divisor throws `DivideByZeroException`.
static uint256 operator %(uint256 left, uint256 right)  // Remainder; zero divisor throws `DivideByZeroException`.
static (uint256 Quotient, uint256 Remainder) DivRem(uint256 dividend, uint256 divisor)  // Returns quotient and remainder together; zero divisor throws `DivideByZeroException`.
bool TryMultiply(ulong factor, out uint256 result)  // Multiplies by a 64-bit factor; on overflow returns false with zero `result`.
uint256 DivRem(ulong divisor, out ulong remainder)  // Returns the quotient by a 64-bit divisor, outputting the remainder; zero throws `DivideByZeroException`.
static ulong Pow10U64(int exponent)  // Returns 10 to the power 0-19; other exponents throw `ArgumentOutOfRangeException`.
static uint256 operator -(uint256 value)  // Two's-complement negation modulo 2^256; it never throws.
static uint256 operator ++(uint256 value)  // Checked increment; `MaxValue` throws `OverflowException`.
static uint256 operator --(uint256 value)  // Checked decrement; zero throws `OverflowException`.
static uint256 operator &(uint256 left, uint256 right)  // Bitwise AND.
static uint256 operator |(uint256 left, uint256 right)  // Bitwise OR.
static uint256 operator ^(uint256 left, uint256 right)  // Bitwise XOR.
static uint256 operator ~(uint256 value)  // Bitwise NOT.
static uint256 operator <<(uint256 value, int shift)  // Left shift discarding high bits; 256 or more gives zero, negative throws `ArgumentOutOfRangeException`.
static uint256 operator >>(uint256 value, int shift)  // Logical right shift; 256 or more gives zero, negative throws `ArgumentOutOfRangeException`.
int LeadingZeroCount()  // Number of leading zero bits; 256 for zero.
int TrailingZeroCount()  // Number of trailing zero bits; 256 for zero.
int PopCount()  // Number of set bits.
static implicit operator uint256(ulong value)  // Converts a `ulong` without loss.
static implicit operator uint256(uint value)  // Converts a `uint` without loss.
static implicit operator uint256(int value)  // Implicitly converts an `int`; a negative value throws `OverflowException`.
static implicit operator uint256(long value)  // Implicitly converts a `long`; a negative value throws `OverflowException`.
static implicit operator uint256(UInt128 value)  // Converts a `UInt128` without loss.
static explicit operator ulong(uint256 value)  // Converts to `ulong`; larger values throw `OverflowException`.
static explicit operator UInt128(uint256 value)  // Converts to `UInt128`; larger values throw `OverflowException`.
BigInteger ToBigInteger()  // Returns the value as a non-negative `BigInteger`.
static implicit operator BigInteger(uint256 value)  // Converts to `BigInteger` without loss.
static explicit operator uint256(BigInteger value)  // Converts from `BigInteger`; negative or over 256 bits throws `OverflowException`.
static implicit operator HexBigInteger(uint256 value)  // Converts to `HexBigInteger` without loss.
static explicit operator uint256(HexBigInteger value)  // Converts from `HexBigInteger`; negative or over 256 bits throws `OverflowException`.
static uint256 Parse(ReadOnlySpan<char> s)  // Parses decimal or `0x` hex characters; invalid or over-range text throws `FormatException`.
static uint256 Parse(ReadOnlySpan<byte> utf8)  // Parses UTF-8 decimal or `0x` hex, optionally quoted; invalid text throws `FormatException`.
static uint256 Parse(string s)  // Parses a decimal or `0x` hex string; `null` throws `ArgumentNullException`, invalid `FormatException`.
static bool TryParse(ReadOnlySpan<char> s, out uint256 result)  // Parses decimal or `0x` hex characters; returns false and zero when invalid.
static bool TryParse(string? s, out uint256 result)  // Parses a decimal or `0x` hex string; returns false and zero for `null` or invalid.
static bool TryParse(ReadOnlySpan<byte> utf8, out uint256 value)  // Parses UTF-8 decimal or `0x` hex, optionally quoted; returns false and zero when invalid.
static uint256 ParseDecimal(ReadOnlySpan<char> value)  // Parses decimal characters only, whitespace trimmed; invalid or over-range text throws `FormatException`.
static bool TryParseDecimal(ReadOnlySpan<char> value, out uint256 result)  // Parses decimal characters only, whitespace trimmed; returns false and zero when invalid.
string ToString(string? format, IFormatProvider? formatProvider)  // Formats as minimal hex or, with `d`/`D`, decimal; other formats throw `FormatException`.
string ToFullHexString()  // Returns exactly 64 lowercase hex digits without `0x`.
string ToDecimalString()  // Returns the value in base 10.
byte[] ToAbiEncoded()  // Returns a new 32-byte big-endian array (one ABI word).
static uint256 FromAbiEncoded(ReadOnlySpan<byte> data)  // Reads the first 32 bytes big-endian, ignoring the rest; fewer throws `ArgumentException`.
string ToEvmHex()  // Returns minimal lowercase `0x` hex, the same text as `ToString()`.
```

### AddressType

Byte-backed enum naming the family of an `Address`.

`enum AddressType : byte`

- `default(AddressType)` is `Evm`.

```csharp
Evm = 0  // EVM address with a 20-byte payload.
Solana = 1  // Solana address with a 32-byte payload.
```

### SignatureType

Byte-backed enum naming the family of a `Signature`.

`enum SignatureType : byte`

- `default(SignatureType)` is `Evm`.

```csharp
Evm = 0  // EVM ECDSA signature: `r`, `s` and `v`, 65 bytes.
Solana = 1  // Solana Ed25519 signature, 64 bytes.
```

### FunctionSelector.Erc20

Predefined ERC-20 function selectors.

`static class FunctionSelector.Erc20`

- A selector does not identify a contract standard: ERC-721 shares `approve`, `transferFrom` and `balanceOf` selectors.

```csharp
static readonly FunctionSelector Transfer  // `transfer(address,uint256)`, `0xa9059cbb`.
static readonly FunctionSelector Approve  // `approve(address,uint256)`, `0x095ea7b3`.
static readonly FunctionSelector TransferFrom  // `transferFrom(address,address,uint256)`, `0x23b872dd`.
static readonly FunctionSelector BalanceOf  // `balanceOf(address)`, `0x70a08231`.
static readonly FunctionSelector Allowance  // `allowance(address,address)`, `0xdd62ed3e`.
static readonly FunctionSelector TotalSupply  // `totalSupply()`, `0x18160ddd`.
```

### FunctionSelector.Erc721

Predefined ERC-721 function selectors.

`static class FunctionSelector.Erc721`

```csharp
static readonly FunctionSelector SafeTransferFrom  // `safeTransferFrom(address,address,uint256)`, `0x42842e0e`.
static readonly FunctionSelector SafeTransferFromWithData  // `safeTransferFrom(address,address,uint256,bytes)`, `0xb88d4fde`.
static readonly FunctionSelector OwnerOf  // `ownerOf(uint256)`, `0x6352211e`.
static readonly FunctionSelector TokenUri  // `tokenURI(uint256)`, `0xc87b56dd`.
```

### uint256.Evm

EVM unit constants.

`static class uint256.Evm`

```csharp
static readonly uint256 WeiPerEther  // 10^18 wei per ether.
static readonly uint256 WeiPerGwei  // 10^9 wei per gwei.
```

### uint256.Solana

Solana unit constants.

`static class uint256.Solana`

```csharp
static readonly uint256 LamportsPerSol  // 10^9 lamports per SOL.
```

## JSON converters

Namespace `EccentricWare.Web3.DataTypes.JsonConverters`. Guide: [JSON converters](../README.md#json-converters).

All nine value types carry `[JsonConverter]` naming these classes, so `System.Text.Json` uses them without registration; a converter added to `JsonSerializerOptions.Converters` takes precedence over the type's attribute.

Every converter is a `sealed class` deriving from `JsonConverter<T>`, holds no mutable state, and declares a public parameterless constructor (default settings) and these overrides:

```csharp
override T Read(ref Utf8JsonReader reader, Type typeToConvert, JsonSerializerOptions options)  // Reads the current token; throws `JsonException` for JSON `null`, an unsupported token type or invalid text.
override T ReadAsPropertyName(ref Utf8JsonReader reader, Type typeToConvert, JsonSerializerOptions options)  // Parses a dictionary key from its text form; throws `JsonException` if the key is invalid.
override void Write(Utf8JsonWriter writer, T value, JsonSerializerOptions options)  // Writes the value as a JSON string in the converter's configured text form.
override void WriteAsPropertyName(Utf8JsonWriter writer, T value, JsonSerializerOptions options)  // Writes the value as a JSON property name, using the same text form as `Write`.
```

For every converter except `HexBytesJsonConverter`, an escaped or segment-split string token longer than the type's longest fully escaped text plus 256 bytes throws `JsonException`.

### AddressJsonConverter

`System.Text.Json` converter between `Address` and JSON strings.

`sealed class AddressJsonConverter : JsonConverter<Address>`

- Reads EVM hex (`0x` plus 40 digits, or 40 bare digits, any case; EIP-55 checksum not verified) or canonical Solana Base58 (32-byte value).
- A bare 40-character text starting `1111111`, without `0`, that is canonical Base58 reads as a Solana address, not EVM.
- Writes lowercase `0x` hex for EVM and Base58 for Solana.
- ASCII whitespace (space, tab, CR, LF) around the text is ignored; embedded quote characters are rejected.

### FunctionSelectorJsonConverter

`System.Text.Json` converter between `FunctionSelector` and hex strings.

`sealed class FunctionSelectorJsonConverter : JsonConverter<FunctionSelector>`

- Reads exactly 8 hex digits, `0x`/`0X` optional, either case; `""` and `"0x"` are rejected.
- Writes lowercase `0x` plus 8 digits.
- ASCII whitespace (space, tab, CR, LF) around the text is ignored; embedded quote characters are rejected.

### Hash32JsonConverter

`System.Text.Json` converter between `Hash32` and strings in hex, Base58 or Base64.

`sealed class Hash32JsonConverter : JsonConverter<Hash32>`

- Reads 64 hex digits (`0x` optional), canonical 32-byte Base58, or padded Base64 (standard or URL-safe), tried in that order.
- Unpadded Base64 is not supported: it is rejected unless it is also valid Base58, which then yields a different hash.
- Writes lowercase hex, with `0x` unless constructed with `false`.
- ASCII whitespace (space, tab, CR, LF) around the text is ignored; embedded quote characters are rejected.

```csharp
Hash32JsonConverter(bool writeWith0xPrefix)  // Creates a converter writing 64 lowercase hex digits, prefixed `0x` only when `writeWith0xPrefix` is true.
bool WriteWith0xPrefix { get; }  // Whether written values carry the `0x` prefix; true for the parameterless constructor.
```

### HexBigIntegerJsonConverter

`System.Text.Json` converter for the signed arbitrary-size `HexBigInteger`.

`sealed class HexBigIntegerJsonConverter : JsonConverter<HexBigInteger>`

- Strings are always hex (`"26"` is 38): optional `+`/`-`, whitespace allowed after the sign, optional `0x`; `"0x"` is zero; `""` or a bare sign fails.
- JSON numbers are read as decimal integers; fractions and exponents are rejected.
- Reading is capped at 4,096 hex digits (16,384 bits for numbers); writing is uncapped, so wider values cannot be read back.
- Writes minimal lowercase `0x` hex strings, negatives as `-0x...`, zero as `0x0`.
- ASCII whitespace (space, tab, CR, LF) around the text is ignored; embedded quote characters are rejected.

### HexBytesJsonConverter

`System.Text.Json` converter between `HexBytes` and hex strings.

`sealed class HexBytesJsonConverter : JsonConverter<HexBytes>`

- Reads hex with optional `0x`, either case, odd length padded with a leading zero nibble; `""` and `"0x"` are empty.
- Writes lowercase `0x` hex; empty is `"0x"`.
- Unescaped values have no size limit; only tokens containing escapes are limited by `MaxEscapedTokenBytes`.
- Dictionary keys above 4,096 decoded bytes throw `JsonException` on read and write.
- ASCII whitespace (space, tab, CR, LF) around the text is ignored; embedded quote characters are rejected.

```csharp
const int DefaultMaxEscapedTokenBytes = 33554432  // Default escaped-token limit: 33,554,432 raw bytes (32 MiB).
const int MaxConfigurableEscapedTokenBytes = 268435456  // Highest escaped-token limit the constructor accepts: 268,435,456 bytes (256 MiB).
const int MaxDictionaryKeyBytes = 4096  // Largest decoded `HexBytes` value accepted or written as a dictionary key: 4,096 bytes.
HexBytesJsonConverter(int maxEscapedTokenBytes)  // Sets the escaped-token limit; throws `ArgumentOutOfRangeException` outside 1 to 268,435,456.
int MaxEscapedTokenBytes { get; }  // Configured raw byte limit for string tokens containing escape sequences.
```

### InstructionDiscriminatorJsonConverter

`System.Text.Json` converter between `InstructionDiscriminator` and hex strings.

`sealed class InstructionDiscriminatorJsonConverter : JsonConverter<InstructionDiscriminator>`

- Reads exactly 16 hex digits, `0x`/`0X` optional, either case.
- Writes lowercase `0x` plus 16 digits.
- ASCII whitespace (space, tab, CR, LF) around the text is ignored; embedded quote characters are rejected.

### Int256JsonConverter

`System.Text.Json` converter between `int256` and strings or JSON integers.

`sealed class Int256JsonConverter : JsonConverter<int256>`

- Strings: optional `+`/`-` (no space after it), then `0x` hex of up to 64 digits or decimal; `"0x"` is zero, `""` fails.
- 64-digit hex with the top bit set, unsigned or `+`-signed, reads as a negative two's-complement value.
- JSON numbers must be integers within the `int256` range.
- Writes a string: non-negative values as minimal `0x` hex, negatives as 64-digit two's-complement hex.
- ASCII whitespace (space, tab, CR, LF) around the text is ignored; embedded quote characters are rejected.
- Decimal or `-`-signed hex values outside the `int256` range are rejected.

### SignatureJsonConverter

`System.Text.Json` converter between `Signature` and hex or Base58 strings.

`sealed class SignatureJsonConverter : JsonConverter<Signature>`

- Reads hex with optional `0x`: 130 digits is EVM, 128 is Solana; or unprefixed canonical 64-byte Base58 as Solana.
- Does not validate the EVM `v` byte or the `r`/`s` ranges.
- Writes lowercase `0x` hex by default; Base58 for Solana only when enabled.
- ASCII whitespace (space, tab, CR, LF) around the text is ignored; embedded quote characters are rejected.

```csharp
SignatureJsonConverter(bool writeSolanaAsBase58)  // Creates a converter that writes Solana signatures as Base58 when `writeSolanaAsBase58` is true.
bool WriteSolanaAsBase58 { get; }  // Whether Solana signatures are written as Base58; false for the parameterless constructor.
```

### UInt256JsonConverter

`System.Text.Json` converter between `uint256` and strings or JSON integers.

`sealed class UInt256JsonConverter : JsonConverter<uint256>`

- Strings: `0x` hex of up to 64 digits, or unsigned decimal; `"0x"` is zero; `""`, signs and unprefixed hex letters fail.
- JSON numbers must be non-negative integers below 2^256; fractions, exponents and `-0` are rejected.
- Writes a minimal lowercase `0x` hex string; zero is `0x0`.
- ASCII whitespace (space, tab, CR, LF) around the text is ignored; embedded quote characters are rejected.

## EF Core value converters

Namespace `EccentricWare.Web3.DataTypes.ValueConverters`. Guide: [EF Core value converters](../README.md#ef-core-valueconverters).

Every converter is a `sealed class` deriving from `ValueConverter<TModel, TProvider>` with these constructors, `X` being the class name:

```csharp
X()  // Creates the converter with its default mapping hints, which for some converters are none.
X(ConverterMappingHints? mappingHints)  // Creates the converter with caller mapping hints; hints that are set override any converter defaults.
```

### AddressValueConverter

EF Core converter storing `Address` as a type byte followed by the address bytes.

`sealed class AddressValueConverter : ValueConverter<Address, byte[]>`

- Layout: `00` + 20 bytes (EVM) or `01` + 32 bytes (Solana); default size hint 33.
- Lexicographic byte order matches `Address` comparison.
- Wrong length, empty or unknown type byte throws `FormatException`.

```csharp
const int MaxPayloadLength = 33  // Largest stored length: 33 bytes (type byte plus a Solana address).
static byte[] AddressToBytes(Address address)  // Returns a new array: type byte, then 20 or 32 address bytes.
static Address BytesToAddress(byte[] payload)  // Decodes that layout; null throws `ArgumentNullException`, malformed data `FormatException`.
```

### FunctionSelectorValueConverter

EF Core converter storing `FunctionSelector` as a sortable `int`.

`sealed class FunctionSelectorValueConverter : ValueConverter<FunctionSelector, int>`

- Stored value is the selector with its top bit flipped (selector minus 2^31), not the raw number.
- Signed integer order matches selector order; no default mapping hints.

### FunctionSelectorBinaryValueConverter

EF Core converter storing `FunctionSelector` as 4 big-endian bytes.

`sealed class FunctionSelectorBinaryValueConverter : ValueConverter<FunctionSelector, byte[]>`

- Lexicographic byte order matches selector order.
- A stored array of any other length throws `FormatException`.

```csharp
static readonly ConverterMappingHints DefaultHints  // Mapping hints specifying a size of 4.
const int StorageSize = 4  // Stored length: 4 bytes.
```

### Hash32ValueConverter

EF Core converter storing `Hash32` as 32 bytes.

`sealed class Hash32ValueConverter : ValueConverter<Hash32, byte[]>`

- Bytes are big-endian, so lexicographic order matches `Hash32` comparison; default size hint 32.
- A stored array of any other length throws `FormatException`.

```csharp
const int StorageSize = 32  // Stored length: 32 bytes.
```

### HexBigIntegerToBytesConverter

EF Core converter storing `HexBigInteger` as variable-length signed bytes.

`sealed class HexBigIntegerToBytesConverter : ValueConverter<HexBigInteger, byte[]>`

- Minimal big-endian two's complement; zero is an empty array, and an empty array reads as zero.
- Byte order does not match numeric order: database `ORDER BY`, `<` and `>` give wrong results.
- No size hint or length limit; a database that treats empty binary as NULL stores zero as NULL, which a non-nullable column rejects.

```csharp
static readonly HexBigIntegerToBytesConverter Default  // Shared converter instance with no mapping hints.
```

### HexBytesValueConverter

EF Core converter storing `HexBytes` as its raw bytes without copying.

`sealed class HexBytesValueConverter : ValueConverter<HexBytes, byte[]>`

- Writing exposes the value's own array and reading wraps the provider's array: mutating either changes the `HexBytes`.
- Any length, including empty; no default size hint.

### HexBytesStringValueConverter

EF Core converter storing `HexBytes` as a lowercase `0x` hex string.

`sealed class HexBytesStringValueConverter : ValueConverter<HexBytes, string>`

- Reading accepts optional `0x`, either case, odd length, surrounding ASCII whitespace and one pair of surrounding double quotes; other text throws `FormatException`.
- Empty is stored as `0x`; no default size hint.

### InstructionDiscriminatorValueConverter

EF Core converter storing `InstructionDiscriminator` as a sortable `long`.

`sealed class InstructionDiscriminatorValueConverter : ValueConverter<InstructionDiscriminator, long>`

- Stored value is the discriminator with its top bit flipped (value minus 2^63), not the raw number.
- Signed integer order matches discriminator order; no default mapping hints.

### InstructionDiscriminatorBinaryValueConverter

EF Core converter storing `InstructionDiscriminator` as its 8 bytes.

`sealed class InstructionDiscriminatorBinaryValueConverter : ValueConverter<InstructionDiscriminator, byte[]>`

- Lexicographic byte order matches discriminator order.
- A stored array of any other length throws `FormatException`.

```csharp
static readonly ConverterMappingHints DefaultHints  // Mapping hints specifying a size of 8.
const int StorageSize = 8  // Stored length: 8 bytes.
```

### Int256BytesValueConverter

EF Core converter storing `int256` as 32 sortable bytes.

`sealed class Int256BytesValueConverter : ValueConverter<int256, byte[]>`

- Big-endian two's complement with the top bit flipped: minimum is all `00`, zero starts `80`.
- Lexicographic byte order matches signed numeric order; default size hint 32.
- A stored array of any other length throws `FormatException`.

```csharp
const int StorageSize = 32  // Stored length: 32 bytes.
```

### SignatureValueConverter

EF Core converter storing `Signature` as 66 bytes.

`sealed class SignatureValueConverter : ValueConverter<Signature, byte[]>`

- Layout: type byte (`00` EVM, `01` Solana), 64 signature bytes, then `v` (zero for Solana).
- Lexicographic byte order matches `Signature` comparison; default size hint 66.
- Wrong length, unknown type or non-zero Solana `v` throws `FormatException`; EVM `v` is not validated.

```csharp
const int StorageSize = 66  // Stored length: 66 bytes.
```

### UInt256BytesValueConverter

EF Core converter storing `uint256` as 32 big-endian bytes.

`sealed class UInt256BytesValueConverter : ValueConverter<uint256, byte[]>`

- Lexicographic byte order matches numeric order; default size hint 32.
- A stored array of any other length throws `FormatException`.

```csharp
const int StorageSize = 32  // Stored length: 32 bytes.
```

## RLP

Namespace `EccentricWare.Web3.DataTypes.Rlp`. Guides: [API](rlp-api.md), [EVM integration](rlp-integration.md), [wire format](rlp-wire-format.md), [security](rlp-security.md), [performance](rlp-performance.md).

### RLPChildEnumerator

Forward-only cursor over the direct children of a validated RLP list.

`ref struct RLPChildEnumerator`

Guide: [enumeration](rlp-api.md#enumerate-direct-children)

- Stack-only `ref struct`; borrows the decoded buffer, which must stay unchanged while in use.
- No `GetEnumerator`, so `foreach` does not compile; copying it copies the position.
- `default` behaves as an empty list.

```csharp
RLPData Current { get; }  // Current child view; throws `InvalidOperationException` unless the last `MoveNext` returned true.
bool MoveNext()  // Advances to the next child; false at the end; throws `InvalidOperationException` if mutation broke a header.
```

### RLPChildrenIndex

Positional access to a list's direct children through a caller-supplied range workspace.

`readonly ref struct RLPChildrenIndex`

Guide: [indexing](rlp-api.md#index-for-positional-access)

- Stack-only `ref struct`; borrows the decoded buffer, which must stay unchanged while in use.
- Also borrows the workspace passed to `TryIndexDirectChildren`; do not modify or reuse it meanwhile.

```csharp
bool IsValid { get; }  // True for an index built by `TryIndexDirectChildren`; false for `default`.
int Count { get; }  // Number of direct children; zero for an empty list or `default`.
RLPStatus TryGetAt(int ordinal, out RLPData child)  // Gets child `ordinal`; `InvalidArgument` if out of range or the index is invalid, `InvalidListBoundary` if the stored range no longer matches a child (buffer changes are not always detected).
```

### RLPData

Zero-copy view of one fully validated RLP item.

`readonly ref struct RLPData`

Guide: [reading](rlp-api.md#reading)

- Stack-only `ref struct`; borrows the decoded buffer, which must stay unchanged while in use.
- `default` is invalid: `Kind` is `None` and both spans are empty.
- All ranges are relative to the start of the originally decoded input, at any depth.

```csharp
bool IsValid { get; }  // True for a view obtained by decoding or traversal; false for `default`.
RLPKind Kind { get; }  // Whether the item is a byte string or a list; `None` for `default`.
ReadOnlySpan<byte> Encoded { get; }  // Aliased bytes of the whole item, including prefix and length bytes.
ReadOnlySpan<byte> Payload { get; }  // Aliased content bytes after the prefix; a single byte below `0x80` is its own payload.
RLPRange EncodedRange { get; }  // Offset and length of the whole item within the decoded input.
RLPRange PayloadRange { get; }  // Offset and length of the content within the decoded input.
int EncodedLength { get; }  // Byte length of the whole encoded item.
int PayloadLength { get; }  // Byte length of the content only.
static RLPStatus TryDecodeComplete(ReadOnlySpan<byte> input, scoped in RLPDecodeLimits limits, out RLPData document, out RLPError error)  // Validates the whole tree as one canonical item without trailing bytes; never throws; sets `error` offset.
RLPStatus TryGetChildren(out RLPChildEnumerator children)  // Gets a child enumerator; `WrongKind` for a byte string, `InvalidArgument` for `default`.
RLPStatus TryIndexDirectChildren(Span<RLPRange> workspace, out RLPChildrenIndex index, out int requiredCount)  // Indexes direct children; `WrongKind` for a byte string, `InvalidArgument` for `default`, and `IndexCapacityExceeded` with `requiredCount`, writing nothing, if `workspace` is short.
RLPStatus TryGetUInt64(out ulong value)  // Reads a canonical integer; `WrongKind` for a list, `NonCanonicalInteger` for a leading zero, `IntegerOverflow` above 8 bytes.
RLPStatus TryCopyEncodedTo(Span<byte> destination, out int written)  // Copies the encoded item verbatim; fails if `destination` is too small or overlaps the source.
```

### RLPDecodeLimits

Size, depth and item budgets applied by `RLPData.TryDecodeComplete`.

`readonly record struct RLPDecodeLimits : IEquatable<RLPDecodeLimits>`

Guide: [limits](rlp-api.md#resource-limits)

- Neither the constructor nor `with` validates; `default` is all zeros and is rejected with `InvalidArgument`.

Record value members: `bool Equals(RLPDecodeLimits other)`, `bool Equals(object? obj)`, `int GetHashCode()`, `string ToString()`, `==`, `!=`.

```csharp
const int HardMaxListDepth = 64  // Highest list depth a decode limit may specify: 64.
RLPDecodeLimits(int MaxEncodedBytes, int MaxListDepth, int MaxItems)  // Creates limits from maximum input bytes, list depth and total item count, without validation.
int MaxEncodedBytes { get; init; }  // Maximum encoded input length in bytes; must be positive.
int MaxListDepth { get; init; }  // Maximum list nesting, 1 to 64; a root list has depth 1.
int MaxItems { get; init; }  // Maximum item count, including the root, nested lists and strings; must be positive.
static RLPDecodeLimits Default { get; }  // Limits of 1,048,576 bytes, depth 32 and 8,192 items.
bool IsValid { get; }  // True when all three budgets are within range.
void Deconstruct(out int MaxEncodedBytes, out int MaxListDepth, out int MaxItems)  // Copies the positional values out in constructor order.
```

### RLPEncoder

Sizes and writes single canonical RLP items into caller buffers, without exceptions.

`static class RLPEncoder`

Guide: [one-shot writing](rlp-api.md#one-shot-rlpencoder)

- On failure nothing is written and the length `out` value is 0; in-place encoding is not supported.
- A magnitude is a big-endian integer without leading `00` bytes; empty means zero.
- There is no one-shot list writer: `RLPWriter` builds lists.

```csharp
static RLPStatus TryGetByteStringLength(ReadOnlySpan<byte> payload, out int totalLength)  // Computes the encoded size of a byte string; `LengthOverflow` if it exceeds `int.MaxValue`.
static int GetUInt64EncodedLength(ulong value)  // Returns the encoded size of an unsigned integer, 1 to 9 bytes.
static RLPStatus TryGetUnsignedMagnitudeLength(ReadOnlySpan<byte> minimalBigEndianMagnitude, out int totalLength)  // Computes the encoded size of a magnitude; `NonCanonicalInteger` for a leading zero byte.
static RLPStatus TryGetListLength(int encodedChildrenLength, out int totalLength)  // Computes header plus children size; `InvalidArgument` if negative, `LengthOverflow` if too large.
static RLPStatus TryWriteByteString(ReadOnlySpan<byte> payload, Span<byte> destination, out int written)  // Writes one byte string; fails with `DestinationTooSmall`, `OverlappingBuffers` or `LengthOverflow`.
static RLPStatus TryWriteUInt64(ulong value, Span<byte> destination, out int written)  // Writes one unsigned integer; `DestinationTooSmall` if it does not fit.
static RLPStatus TryWriteUnsignedMagnitude(ReadOnlySpan<byte> minimalBigEndianMagnitude, Span<byte> destination, out int written)  // Writes one integer from big-endian bytes; rejects a leading zero with `NonCanonicalInteger`.
```

### RLPError

Failure status and byte offset reported by `RLPData.TryDecodeComplete`.

`readonly record struct RLPError : IEquatable<RLPError>`

- On success it is `default` (`Success`, offset 0).
- Offset: -1 for bad limits, `MaxEncodedBytes` for `TooLarge`, input length for `TruncatedInput`, root end for `TrailingData`.

Record value members: `bool Equals(RLPError other)`, `bool Equals(object? obj)`, `int GetHashCode()`, `string ToString()`, `==`, `!=`.

```csharp
RLPError(RLPStatus Status, int Offset)  // Creates a status and offset pair.
RLPStatus Status { get; init; }  // Outcome of the decode.
int Offset { get; init; }  // Byte offset in the input where the failure was detected, or -1 for invalid limits.
void Deconstruct(out RLPStatus Status, out int Offset)  // Copies the positional values out in constructor order.
```

### RLPKind

Byte-sized kind of an RLP item.

`enum RLPKind : byte`

```csharp
None = 0  // No item; the kind of `default(RLPData)`.
ByteString = 1  // A byte string, including empty and single-byte forms.
List = 2  // A list of items, including the empty list.
```

### RLPRange

Offset and length of bytes within a decoded RLP input.

`readonly record struct RLPRange : IEquatable<RLPRange>`

- A plain value pair: nothing validates it.

Record value members: `bool Equals(RLPRange other)`, `bool Equals(object? obj)`, `int GetHashCode()`, `string ToString()`, `==`, `!=`.

```csharp
RLPRange(int Offset, int Length)  // Creates a range from an offset and a byte length, without validation.
int Offset { get; init; }  // Zero-based byte offset from the start of the decoded input.
int Length { get; init; }  // Length in bytes.
void Deconstruct(out int Offset, out int Length)  // Copies the positional values out in constructor order.
```

### RLPStatus

Byte-sized result code of RLP `Try*` operations.

`enum RLPStatus : byte`

Guide: [status reference](rlp-api.md#status-reference)

- Every value other than `Success` is a failure.

```csharp
Success = 0  // The operation succeeded.
InvalidArgument = 1  // Bad limits, ordinal or negative length, a `default` view, or a non-EVM address or signature.
EmptyInput = 2  // No input to decode, or `TryComplete` before anything was written.
TruncatedInput = 3  // The root item needs more bytes than the input has.
NonCanonicalEncoding = 4  // A redundant length or single-byte string encoding.
TrailingData = 5  // Bytes remain after the root item.
InvalidListBoundary = 6  // A child or write exceeds its list, or buffers changed after validation.
LengthOverflow = 7  // A length exceeds `int.MaxValue`.
TooLarge = 8  // Input is longer than `MaxEncodedBytes`.
TooDeep = 9  // List depth limit exceeded, or the writer's list workspace is full.
TooManyItems = 10  // Item count limit exceeded.
WrongKind = 11  // A list was found where a byte string is required, or the reverse.
NonCanonicalInteger = 12  // An integer has a leading zero byte.
IntegerOverflow = 13  // An integer is wider than the requested type.
DestinationTooSmall = 14  // The output buffer is too small.
IndexCapacityExceeded = 15  // The index workspace cannot hold every child.
OverlappingBuffers = 16  // Source and destination buffers overlap.
WriterStateInvalid = 17  // The writer is `default` or already completed.
UnbalancedList = 18  // No list is open to end, or an open list is incomplete.
ExtraRoot = 19  // A second top-level item was attempted.
InvalidFixedLength = 20  // A byte string does not have the required length (selector: fewer than 4 bytes).
InvalidSignatureV = 21  // Parity is not 0 or 1, or legacy `v` is not 27, 28 or at least 35.
```

### RLPTypedExtensions

RLP readers, sizers and writers for the library's value types.

`static class RLPTypedExtensions`

Guide: [typed adapters](rlp-api.md#typed-adapters-rlptypedextensions), [signature fields](rlp-api.md#signature-fields-v-chain-id-and-signaturev)

- Readers set every `out` value to default or false on failure; a list gives `WrongKind`, a `default` item `InvalidArgument`.
- Writers add one item, are atomic, and return `RLPWriter` state, capacity and boundary statuses.
- No schema, field-count or transaction type checks, and no `r`/`s` range checks on signatures.
- Signature readers return `V` as parity 0 or 1; writer and sizer overloads taking a `Signature` accept 0, 1, 27 or 28.
- There is no whole-signature writer; `r` and `s` are integers on the wire, not fixed 32-byte strings.

```csharp
const int AddressEncodedLength = 21  // Encoded size of an EVM address item: 21 bytes.
const int Hash32EncodedLength = 33  // Encoded size of a `Hash32` item: 33 bytes.
static RLPStatus TryGetUInt256(this in RLPData data, out uint256 value)  // Reads a canonical integer; `WrongKind` for a list, `NonCanonicalInteger` for a leading zero, `IntegerOverflow` above 32 bytes.
static RLPStatus TryGetHash32(this in RLPData data, out Hash32 value)  // Reads exactly 32 bytes as a hash; otherwise `InvalidFixedLength`.
static RLPStatus TryGetAddress(this in RLPData data, out Address value)  // Reads exactly 20 bytes as an EVM address; empty or other lengths give `InvalidFixedLength`.
static RLPStatus TryGetOptionalAddress(this in RLPData data, out Address value, out bool isEmpty)  // Reads a 20-byte address, or an empty string setting `isEmpty` true with a default value.
static RLPStatus TryGetFunctionSelector(this in RLPData data, out FunctionSelector selector)  // Takes the first 4 bytes of a byte string; shorter data gives `InvalidFixedLength`.
static RLPStatus TryGetEvmYParitySignature(in RLPData yParity, in RLPData r, in RLPData s, out Signature signature)  // Builds an EVM signature from typed-transaction `yParity` (empty or `01`), `r` and `s` integers.
static RLPStatus TryGetEvmLegacySignature(in RLPData v, in RLPData r, in RLPData s, out Signature signature, out ulong? chainId)  // Builds a signature from legacy `v` (27, 28 or at least 35), `r`, `s`; `chainId` null for 27/28.
static int GetUInt256EncodedLength(uint256 value)  // Returns the encoded size of a `uint256` integer item, 1 to 33 bytes.
static RLPStatus TryGetEvmLegacyVEncodedLength(byte yParity, ulong? chainId, out int totalLength)  // Computes legacy `v` item size from parity and chain id; parity above 1 is `InvalidSignatureV`.
static RLPStatus TryGetEvmLegacyVEncodedLength(in Signature signature, ulong? chainId, out int totalLength)  // Computes legacy `v` size from `signature.V`; non-EVM gives `InvalidArgument`, bad `V` `InvalidSignatureV`.
static RLPStatus TryWriteUInt256(this ref RLPWriter writer, uint256 value)  // Writes a `uint256` as a minimal canonical integer.
static RLPStatus TryWriteHash32(this ref RLPWriter writer, Hash32 value)  // Writes a hash as a fixed 32-byte string, keeping leading zeros.
static RLPStatus TryWriteAddress(this ref RLPWriter writer, Address value)  // Writes a 20-byte EVM address; a Solana address gives `InvalidArgument`.
static RLPStatus TryWriteEvmYParity(this ref RLPWriter writer, byte yParity)  // Writes parity 0 or 1 as an integer; other values give `InvalidSignatureV`.
static RLPStatus TryWriteEvmLegacyV(this ref RLPWriter writer, byte yParity, ulong? chainId)  // Writes `v` as `27 + yParity`, or `35 + 2 * chainId + yParity`; parity above 1 fails.
static RLPStatus TryWriteEvmYParity(this ref RLPWriter writer, in Signature signature)  // Writes the parity from `signature.V` (0, 1, 27, 28); non-EVM signatures give `InvalidArgument`.
static RLPStatus TryWriteEvmLegacyV(this ref RLPWriter writer, in Signature signature, ulong? chainId)  // Writes legacy `v` using parity from `signature.V`, with the chain id taken only from `chainId`; non-EVM gives `InvalidArgument`, a bad `V` `InvalidSignatureV`.
```

### RLPWriter

Builds one canonical RLP item, possibly nested lists, in caller buffers.

`ref struct RLPWriter`

Guide: [framed writing](rlp-api.md#framed-rlpwriter)

- Mutable `ref struct`: keep one instance, pass by `ref`, never copy or call through `in`/`readonly`.
- Borrows `destination` and the workspace; failed calls change neither output nor writer state.
- Item writes can return `WriterStateInvalid`, `ExtraRoot`, `InvalidListBoundary` (in a list) or `DestinationTooSmall` (at root).
- `default` rejects every operation with `WriterStateInvalid`.
- Depth is limited only by the workspace, so it can exceed the decoder's maximum of 64.

```csharp
RLPWriter(Span<byte> destination, Span<int> listEndWorkspace)  // Creates a writer; `listEndWorkspace` length is the maximum number of simultaneously open lists.
RLPStatus TryBeginList(int encodedChildrenLength)  // Writes a list header, given the exact total encoded size of its children; `InvalidArgument` if negative, `TooDeep` if the workspace is full.
RLPStatus TryWriteByteString(scoped ReadOnlySpan<byte> payload)  // Writes one byte string; `OverlappingBuffers` if `payload` overlaps the output region.
RLPStatus TryWriteUInt64(ulong value)  // Writes one canonical unsigned integer; zero is encoded as an empty string.
RLPStatus TryWriteUnsignedMagnitude(scoped ReadOnlySpan<byte> minimalBigEndianMagnitude)  // Writes an integer from big-endian bytes; a leading zero gives `NonCanonicalInteger`.
RLPStatus TryWriteEncoded(in RLPData validatedItem)  // Copies a validated item verbatim; `default` gives `InvalidArgument`, overlap `OverlappingBuffers`.
RLPStatus TryEndList()  // Closes the innermost list; `UnbalancedList` if none is open or its announced bytes are incomplete.
RLPStatus TryComplete(out int written)  // Finishes one complete root and sets `written`; fails with `UnbalancedList` or `EmptyInput` otherwise.
```

## ABI codec

Namespace `EccentricWare.Web3.DataTypes.ABI`. Guides: [API](abi-api.md), [wire format](abi-wire-format.md), [security](abi-security.md), [conformance](abi-conformance.md), [performance](abi-performance.md), [design notes](abi-design-notes.md).

### ABICallData

Stack-only validated view of one function call: four-byte selector followed by the arguments.

`readonly ref struct ABICallData`

Guide: [decoding](abi-api.md#decoding)

- Borrows the input bytes, which must stay unchanged while the view or anything read from it is used.
- `default(ABICallData)` is invalid: zero selector, empty `EncodedCall`, invalid `Arguments`.

```csharp
bool IsValid { get; }  // True for a view produced by a successful `TryDecode`; false for `default`.
uint Selector { get; }  // Selector as a big-endian number; 0 for an invalid view.
FunctionSelector FunctionSelector { get; }  // The same selector as a `FunctionSelector` value; `default` for an invalid view.
ReadOnlySpan<byte> EncodedCall { get; }  // The whole call including the selector, aliasing the input; empty for an invalid view.
ABIData Arguments { get; }  // Validated argument view starting at call byte 4; its ranges exclude the selector.
static bool TryDecode(ReadOnlySpan<byte> callBytes, ABIFunctionSchema function, scoped in ABIDecodeLimits limits, out ABICallData call, out ABIStatus status)  // Checks limits, total size, selector and canonical arguments; returns false with a status and default view.
static bool TryDecode(ReadOnlySpan<byte> callBytes, ABIFunctionSchema function, scoped in ABIDecodeLimits limits, out ABICallData call, out ABIStatus status, out ABIError error)  // Validates a whole call like the five-argument form and also reports `ABIError`, with argument-relative offsets.
bool TryTranslateArgumentRange(ABIRange argumentRange, out ABIRange callRange)  // Adds 4 to an in-bounds argument range; false if invalid; does not prove the range is a field.
```

### ABICallEncoder

Stack-only writer that encodes selector plus arguments into a caller buffer, following the schema.

`ref struct ABICallEncoder`

- Instance write members behave as `ABIWriter`'s: any failure faults the writer and later calls return `InvalidWriterState`.
- `MaxEncodedBytes` includes the four selector bytes.
- `destination` and `scratch` are exclusively borrowed and must not overlap; `default` is unusable.
- `TryBegin` needs as many scratch frames as `ABIWriter.TryBegin` does.

```csharp
static bool TryBegin(ABIFunctionSchema function, Span<byte> destination, Span<ABIWriteFrame> scratch, scoped in ABIEncodeLimits limits, out ABICallEncoder encoder, out ABIStatus status)  // Writes the selector and opens the arguments; on failure the destination is untouched.
bool TryFinish(out int callBytesWritten, out ABIStatus status)  // Completes the call and returns its length including the selector; 0 on failure, which faults the writer.
```

### ABICompileLimits

Resource budgets for compiling a schema.

`readonly record struct ABICompileLimits : IEquatable<ABICompileLimits>`

- `default` is all zeros and invalid: compile calls fail with `InvalidArgument` and reason `InvalidLimits`.
- Depth counts the root tuple as 1 and each nested level, including leaf values.

Record value members: `bool Equals(ABICompileLimits other)`, `bool Equals(object? obj)`, `int GetHashCode()`, `string ToString()`, `==`, `!=`.

```csharp
const int HardMaxSchemaDepth = 32  // Highest permitted `MaxSchemaDepth`.
ABICompileLimits(int MaxSchemaNodes, int MaxSchemaDepth, int MaxFixedArrayElements, int MaxTupleElements, int MaxStaticEncodedBytes)  // Creates limits without validating them; check `IsValid`.
int MaxSchemaNodes { get; init; }  // Maximum type nodes in one schema.
int MaxSchemaDepth { get; init; }  // Maximum schema depth, 1 to 32.
int MaxFixedArrayElements { get; init; }  // Maximum `k` accepted in a fixed array `T[k]`.
int MaxTupleElements { get; init; }  // Maximum members in one tuple, including the argument list.
int MaxStaticEncodedBytes { get; init; }  // Maximum head or static encoded size of a tuple or fixed array, in bytes.
static ABICompileLimits Default { get; }  // 4096 nodes, depth 32, fixed arrays 4096, tuples 1024, 262144 static bytes.
bool IsValid { get; }  // True when every value is positive and depth does not exceed 32.
void Deconstruct(out int MaxSchemaNodes, out int MaxSchemaDepth, out int MaxFixedArrayElements, out int MaxTupleElements, out int MaxStaticEncodedBytes)  // Copies the positional values out in constructor order.
```

### ABIData

Stack-only validated view of one encoded argument tuple, read by path.

`readonly ref struct ABIData`

Guide: [decoding](abi-api.md#decoding), [paths](abi-api.md#paths-and-the-locator)

- A path holds zero-based indices through tuples and arrays; the empty path is the root tuple.
- Borrows the input: returned spans alias it, and ranges are relative to argument byte 0.
- `default` is invalid and every instance accessor returns `InvalidArgument`; failed accessors reset their outputs.
- Path errors (`InvalidPath`) take precedence over `TypeMismatch`.
- If the bytes change after validation, accessors stay in bounds but results are unreliable and may return `Truncated`, `InvalidOffset` or `NonCanonicalLayout`.

```csharp
bool IsValid { get; }  // True for a view produced by successful validation; false for `default`.
ReadOnlySpan<byte> EncodedBytes { get; }  // The validated argument document; empty for `default` and for a schema that encodes to no bytes.
ABISchema? Schema { get; }  // Schema used for validation; null for an invalid view.
static bool TryDecodeComplete(ReadOnlySpan<byte> encodedArguments, ABISchema schema, scoped in ABIDecodeLimits limits, out ABIData data, out ABIStatus status)  // Accepts exactly one canonical encoding of the schema, no selector or trailing bytes; else false with status.
static bool TryDecodeComplete(ReadOnlySpan<byte> encodedArguments, ABISchema schema, scoped in ABIDecodeLimits limits, out ABIData data, out ABIStatus status, out ABIError error)  // Validates like the five-argument form and also reports `ABIError` with failing offset and schema node.
bool TryLocate(scoped ReadOnlySpan<int> path, out ABIFieldLocation field, out ABIStatus status)  // Returns the field's head range, value range and kind in time proportional to path depth, without scanning siblings or descendants.
bool TryGetArrayLength(scoped ReadOnlySpan<int> path, out int length, out ABIStatus status)  // Returns the element count of a fixed or dynamic array; `TypeMismatch` otherwise.
bool TryGetWord(scoped ReadOnlySpan<int> path, out ReadOnlySpan<byte> word, out ABIStatus status)  // Returns the raw 32-byte word of `uintN`, `intN`, `address`, `bool`, `bytesM` or `function`; not fixed-point.
bool TryGetUInt64(scoped ReadOnlySpan<int> path, out ulong value, out ABIStatus status)  // Reads a `uintN` field; `ValueOutOfRange` if the value exceeds 64 bits.
bool TryGetInt64(scoped ReadOnlySpan<int> path, out long value, out ABIStatus status)  // Reads an `intN` field; `ValueOutOfRange` if outside signed 64-bit range.
bool TryGetAddress(scoped ReadOnlySpan<int> path, out ReadOnlySpan<byte> address20, out ABIStatus status)  // Returns the 20 address bytes of an `address` field, aliasing the input.
bool TryGetBool(scoped ReadOnlySpan<int> path, out bool value, out ABIStatus status)  // Reads a `bool` field.
bool TryGetBytePayload(scoped ReadOnlySpan<int> path, out ReadOnlySpan<byte> payload, out ABIRange payloadRange, out ABIStatus status)  // Returns `bytes` or `string` content and its range, without length or padding; no UTF-8 check.
bool TryGetStringUtf8Validated(scoped ReadOnlySpan<int> path, out ReadOnlySpan<byte> utf8, out ABIRange payloadRange, out ABIStatus status)  // Returns `string` content after strict UTF-8 validation; `InvalidUtf8` if ill-formed, `TypeMismatch` for `bytes`.
bool TryGetFixedBytes(scoped ReadOnlySpan<int> path, out ReadOnlySpan<byte> value, out ABIStatus status)  // Returns the M significant bytes of a `bytesM` field, without padding.
bool TryGetFunction(scoped ReadOnlySpan<int> path, out ReadOnlySpan<byte> address20, out uint selector, out ABIStatus status)  // Returns the 20 address bytes and big-endian selector of a `function` field.
bool TryGetSignedScaledWord(scoped ReadOnlySpan<int> path, out ReadOnlySpan<byte> word32, out byte scale, out ABIStatus status)  // Returns the unrounded scaled word of a `fixedMxN` field and its decimal scale N.
bool TryGetUnsignedScaledWord(scoped ReadOnlySpan<int> path, out ReadOnlySpan<byte> word32, out byte scale, out ABIStatus status)  // Returns the unrounded scaled word of a `ufixedMxN` field and its decimal scale N.
bool TryGetUInt256Word(scoped ReadOnlySpan<int> path, out ReadOnlySpan<byte> word32, out ABIStatus status)  // Returns the 32-byte big-endian word of any `uintN` field; not `ufixed`.
bool TryGetInt256Word(scoped ReadOnlySpan<int> path, out ReadOnlySpan<byte> word32, out ABIStatus status)  // Returns the 32-byte two's-complement word of any `intN` field; not `fixed`.
static bool TryCompareUnsigned256(ReadOnlySpan<byte> left, ReadOnlySpan<byte> right, out int comparison, out ABIStatus status)  // Compares two 32-byte big-endian unsigned words to -1, 0 or 1; other lengths give `InvalidArgument`.
static bool TryCompareSigned256(ReadOnlySpan<byte> left, ReadOnlySpan<byte> right, out int comparison, out ABIStatus status)  // Compares two 32-byte two's-complement words to -1, 0 or 1; other lengths give `InvalidArgument`.
```

### ABIDecodeLimits

Resource budgets for validating encoded data.

`readonly record struct ABIDecodeLimits : IEquatable<ABIDecodeLimits>`

Guide: [limits](abi-api.md#resource-limits), [defaults](abi-security.md#default-limits-and-where-they-meet)

- `default` is invalid and makes decoding return `InvalidArgument`.
- The root tuple is at depth 1 and each level of nesting below it, leaf values included, adds 1, so `(uint256)` needs depth 2.

Record value members: `bool Equals(ABIDecodeLimits other)`, `bool Equals(object? obj)`, `int GetHashCode()`, `string ToString()`, `==`, `!=`.

```csharp
const int HardMaxValueDepth = 32  // Highest permitted `MaxValueDepth`.
ABIDecodeLimits(int MaxEncodedBytes, int MaxValueDepth, int MaxArrayElements, int MaxVisitedValues, int MaxWorkUnits)  // Creates limits without validating them; check `IsValid`.
int MaxEncodedBytes { get; init; }  // Maximum input bytes (whole call including selector for `ABICallData`); excess gives `InputTooLarge`.
int MaxValueDepth { get; init; }  // Maximum value depth, 1 to 32; excess gives `DepthLimitExceeded`.
int MaxArrayElements { get; init; }  // Maximum count of any one dynamic array; fixed arrays are not covered; excess gives `ElementLimitExceeded`.
int MaxVisitedValues { get; init; }  // Maximum values visited, including the root; excess gives `WorkLimitExceeded`.
int MaxWorkUnits { get; init; }  // Maximum work units (values entered plus words examined); excess gives `WorkLimitExceeded`.
static ABIDecodeLimits Default { get; }  // 262144 bytes, depth 16, 4096 array elements, 16384 values, 100000 work units.
bool IsValid { get; }  // True when every value is positive and depth does not exceed 32.
void Deconstruct(out int MaxEncodedBytes, out int MaxValueDepth, out int MaxArrayElements, out int MaxVisitedValues, out int MaxWorkUnits)  // Copies the positional values out in constructor order.
```

### ABIEncodeLimits

Resource budgets for writing or measuring an encoding.

`readonly record struct ABIEncodeLimits : IEquatable<ABIEncodeLimits>`

- `default` is invalid and makes `TryBegin` return `InvalidArgument`.
- The root tuple is at depth 1 and each level of nesting below it, leaf values included, adds 1, so `(uint256)` needs depth 2.

Record value members: `bool Equals(ABIEncodeLimits other)`, `bool Equals(object? obj)`, `int GetHashCode()`, `string ToString()`, `==`, `!=`.

```csharp
const int HardMaxValueDepth = 32  // Highest permitted `MaxValueDepth`.
ABIEncodeLimits(int MaxEncodedBytes, int MaxValueDepth, int MaxArrayElements, int MaxWrittenValues, int MaxWorkUnits)  // Creates limits without validating them; check `IsValid`.
int MaxEncodedBytes { get; init; }  // Maximum output bytes: includes the selector for `ABICallEncoder`, arguments only for `ABIWriter` and `ABIMeasurer`; excess gives `InputTooLarge`.
int MaxValueDepth { get; init; }  // Maximum value depth, 1 to 32; excess gives `DepthLimitExceeded`.
int MaxArrayElements { get; init; }  // Maximum element count of any one dynamic array; fixed arrays are not covered; excess gives `ElementLimitExceeded`.
int MaxWrittenValues { get; init; }  // Maximum values written, including the root; excess gives `WorkLimitExceeded`.
int MaxWorkUnits { get; init; }  // Maximum work units, charged as the decoder charges them; excess gives `WorkLimitExceeded`.
static ABIEncodeLimits Default { get; }  // 262144 bytes, depth 16, 4096 array elements, 16384 values, 100000 work units.
bool IsValid { get; }  // True when every value is positive and depth does not exceed 32.
void Deconstruct(out int MaxEncodedBytes, out int MaxValueDepth, out int MaxArrayElements, out int MaxWrittenValues, out int MaxWorkUnits)  // Copies the positional values out in constructor order.
```

### ABIError

Diagnostic from a decode: status, failing offset and schema node; no payload bytes.

`readonly record struct ABIError : IEquatable<ABIError>`

- On success the out value is `default` (`Success`, offset 0, node 0), not -1.

Record value members: `bool Equals(ABIError other)`, `bool Equals(object? obj)`, `int GetHashCode()`, `string ToString()`, `==`, `!=`.

```csharp
ABIError(ABIStatus Status, int DocumentOffset, int SchemaNode)  // Creates a diagnostic record.
ABIStatus Status { get; init; }  // Status the decode returned.
int DocumentOffset { get; init; }  // Argument-relative byte offset of the failure; -1 for argument, size or selector failures.
int SchemaNode { get; init; }  // Internal pre-order schema node index (root 0), -1 if none; no public API maps it.
void Deconstruct(out ABIStatus Status, out int DocumentOffset, out int SchemaNode)  // Copies the positional values out in constructor order.
```

### ABIFieldLocation

Byte ranges and kind of one located field.

`readonly record struct ABIFieldLocation : IEquatable<ABIFieldLocation>`

Record value members: `bool Equals(ABIFieldLocation other)`, `bool Equals(object? obj)`, `int GetHashCode()`, `string ToString()`, `==`, `!=`.

```csharp
ABIFieldLocation(ABIRange HeadRange, ABIRange ValueRange, ABITypeKind Kind)  // Creates a location record.
ABIRange HeadRange { get; init; }  // Slot in the parent's head (the offset word if dynamic); root tuple head for the empty path.
ABIRange ValueRange { get; init; }  // The field's full encoding (its tail, including count or length word, if dynamic).
ABITypeKind Kind { get; init; }  // ABI kind of the field.
void Deconstruct(out ABIRange HeadRange, out ABIRange ValueRange, out ABITypeKind Kind)  // Copies the positional values out in constructor order.
```

### ABIMeasureFrame

Opaque caller-allocated scratch element used by `ABIMeasurer`.

`struct ABIMeasureFrame`

- No public members.

### ABIMeasurer

Stack-only dry run of the writer that computes the encoded argument length without writing.

`ref struct ABIMeasurer`

- Applies the same schema, value and budget checks as `ABIWriter`; destination and overlap failures cannot occur.
- Any failure faults it; `default` is unusable.
- `MaxEncodedBytes` bounds the arguments only, so `ABICallEncoder` under the same limits rejects a measured length that exceeds `MaxEncodedBytes` minus 4.
- `TryBegin` needs as many scratch frames as `ABIWriter.TryBegin` does.

```csharp
static bool TryBegin(ABISchema schema, Span<ABIMeasureFrame> scratch, scoped in ABIEncodeLimits limits, out ABIMeasurer measurer, out ABIStatus status)  // Opens a measurement; false for null schema, invalid limits, too few frames or oversized head.
bool TryFinish(out int encodedLength, out ABIStatus status)  // Returns the argument length in bytes, excluding any selector; 0 on failure.
```

### Members of ABIWriter, ABICallEncoder and ABIMeasurer

Each of the three types declares all of these instance members.

```csharp
bool TryWriteUInt64(ulong value, out ABIStatus status)  // Supplies the next `uintN` slot from a `ulong`; `ValueOutOfRange` if it exceeds N bits.
bool TryWriteInt64(long value, out ABIStatus status)  // Supplies the next `intN` slot from a `long`; `ValueOutOfRange` if outside N bits.
bool TryWriteUInt256Word(scoped ReadOnlySpan<byte> word32, out ABIStatus status)  // Supplies a `uintN` slot from a 32-byte big-endian word; wrong length `InvalidArgument`, excess bits `ValueOutOfRange`.
bool TryWriteInt256Word(scoped ReadOnlySpan<byte> word32, out ABIStatus status)  // Supplies `intN` from a 32-byte two's-complement word; wrong length `InvalidArgument`, too wide `ValueOutOfRange`.
bool TryWriteAddress(scoped ReadOnlySpan<byte> address20, out ABIStatus status)  // Supplies an `address` slot from exactly 20 bytes, else `InvalidArgument`.
bool TryWriteBool(bool value, out ABIStatus status)  // Supplies the next `bool` slot.
bool TryWriteFixedBytes(scoped ReadOnlySpan<byte> bytes, out ABIStatus status)  // Supplies a `bytesM` slot from exactly M bytes, else `InvalidArgument`; no padding or truncation of input.
bool TryWriteFunction(scoped ReadOnlySpan<byte> address20, uint selector, out ABIStatus status)  // Supplies a `function` slot from a 20-byte address, else `InvalidArgument`, and a selector.
bool TryWriteBytes(scoped ReadOnlySpan<byte> bytes, out ABIStatus status)  // Supplies a `bytes` or `string` slot; `string` content must be valid UTF-8 or `InvalidUtf8`.
bool TryWriteStringUtf8(scoped ReadOnlySpan<byte> utf8Bytes, out ABIStatus status)  // Supplies a `string` slot only, from valid UTF-8 bytes; `bytes` slots give `TypeMismatch`.
bool TryWriteSignedScaledWord(scoped ReadOnlySpan<byte> word32, out ABIStatus status)  // Supplies a `fixedMxN` slot from an already scaled 32-byte signed word; a wrong length gives `InvalidArgument` and a value outside M bits `ValueOutOfRange`.
bool TryWriteUnsignedScaledWord(scoped ReadOnlySpan<byte> word32, out ABIStatus status)  // Supplies a `ufixedMxN` slot from an already scaled 32-byte unsigned word; a wrong length gives `InvalidArgument` and a value outside M bits `ValueOutOfRange`.
bool TryBeginTuple(out ABIStatus status)  // Opens the next slot, which must be a tuple; close it with `TryEndContainer`.
bool TryBeginFixedArray(out ABIStatus status)  // Opens the next slot, which must be `T[k]`; supply exactly k elements, then close.
bool TryBeginDynamicArray(int elementCount, out ABIStatus status)  // Opens `T[]` with a declared count; negative `InvalidArgument`, over limit `ElementLimitExceeded`; then close.
bool TryEndContainer(out ABIStatus status)  // Closes the innermost container; `IncompleteWrite` if elements are missing, `InvalidWriterState` at root.
```

### ABIRange

A byte offset and length pair with no proof of validity.

`readonly record struct ABIRange : IEquatable<ABIRange>`

- Coordinates depend on the producer: argument bytes (`ABIData`), call bytes (`ABICallData.TryTranslateArgumentRange`), transaction calldata (`NestedCall.CalldataRange`, `NestedCallWalkResult.FailedCalldataRange`) or envelope bytes (`EvmTransactionView`).

Record value members: `bool Equals(ABIRange other)`, `bool Equals(object? obj)`, `int GetHashCode()`, `string ToString()`, `==`, `!=`.

```csharp
ABIRange(int Offset, int Length)  // Creates a range without validation.
int Offset { get; init; }  // Start offset in bytes.
int Length { get; init; }  // Length in bytes.
void Deconstruct(out int Offset, out int Length)  // Copies the positional values out in constructor order.
```

### ABIStatus

Byte status of ABI schema, decode, access and write operations; only `Success` means success.

`enum ABIStatus : byte`

Guide: [status reference](abi-api.md#status-reference)

```csharp
Success = 0  // The operation succeeded.
InvalidArgument = 1  // Null input, invalid limits, default view, wrong source length, negative count, non-EVM address or overlapping scratch.
InvalidSchema = 2  // Schema text or definition is invalid (syntax, type, width, precision, name, cycle or negative length).
UnsupportedSchema = 3  // Well-formed but unsupported schema: a zero-length fixed array `T[0]`.
InputTooLarge = 4  // Input, or output being written, would exceed `MaxEncodedBytes`.
InvalidSelector = 5  // Call is shorter than four bytes or its selector differs from the function's.
InvalidPath = 6  // Path has a negative or out-of-range index, or steps into a primitive, `bytes` or `string`.
TypeMismatch = 7  // The field or next slot is not a kind or width the member serves.
Truncated = 8  // A required head, word, count, length or payload is not contained in the input.
InvalidOffset = 9  // A dynamic offset word is unusable (wider than 31 bits, not 32-byte aligned, beyond the input or pointing into its own head), or the bytes changed after validation.
NonCanonicalLayout = 10  // Trailing bytes, or a plausible offset that is not the next canonical tail (gap, overlap or reordering).
InvalidPadding = 11  // Non-zero padding in `bytesM`, `function`, `bytes` or `string`.
InvalidScalar = 12  // Decoded word invalid for its type: bad high bits or sign extension, dirty address, or `bool` above 1.
ValueOutOfRange = 13  // A value does not fit the requested .NET type or the declared ABI width.
InvalidUtf8 = 14  // Ill-formed UTF-8 found by `TryGetStringUtf8Validated` or when writing a `string`.
SourceOverlapsDestination = 15  // A write's source span overlaps the destination buffer.
ArithmeticOverflow = 16  // A schema size or array-length number overflowed `int` while compiling or parsing.
DepthLimitExceeded = 17  // Nesting exceeds `MaxValueDepth`, `MaxSchemaDepth` or the parser's depth of 32.
ElementLimitExceeded = 18  // Dynamic array count over limit, too many values supplied, or a compile size limit exceeded.
WorkLimitExceeded = 19  // The value budget or work-unit budget is exhausted.
InsufficientDestination = 20  // The destination buffer is too small.
InsufficientScratch = 21  // The scratch span has too few frames for the schema.
IncompleteWrite = 22  // A container was closed, or the document finished, before all its values were supplied.
InvalidWriterState = 23  // Writer is default, faulted, completed or lost its scratch, or `TryEndContainer` was called at the root.
```

### ABITypedExtensions

Extension methods reading and writing library value types on `ABIData`, `ABIWriter`, `ABICallEncoder` and `ABIMeasurer`.

`static class ABITypedExtensions`

Guide: [typed adapters](abi-api.md#typed-adapters)

- Reads follow `ABIData` status rules; writes follow writer rules and any failure faults the writer.
- With `out var`, `TryGetAddress` and `TryGetFunction` bind the span-returning `ABIData` instance methods instead.
- Argument expressions such as negative `int` to `uint256` or overflowing arithmetic throw before the codec runs.

```csharp
static bool TryGetUInt256(this in ABIData data, scoped ReadOnlySpan<int> path, out uint256 value, out ABIStatus status)  // Reads any `uintN` field as `uint256`; zero on failure.
static bool TryGetInt256(this in ABIData data, scoped ReadOnlySpan<int> path, out int256 value, out ABIStatus status)  // Reads any `intN` field as `int256`; zero on failure.
static bool TryGetAddress(this in ABIData data, scoped ReadOnlySpan<int> path, out Address address, out ABIStatus status)  // Reads an `address` field as an EVM `Address`; failure leaves `default`, which looks like zero address.
static bool TryGetBytes32(this in ABIData data, scoped ReadOnlySpan<int> path, out Hash32 value, out ABIStatus status)  // Reads exactly `bytes32` as `Hash32`; other widths give `TypeMismatch`.
static bool TryGetBytes4(this in ABIData data, scoped ReadOnlySpan<int> path, out FunctionSelector value, out ABIStatus status)  // Reads exactly `bytes4` as `FunctionSelector`; other widths give `TypeMismatch`.
static bool TryGetFunction(this in ABIData data, scoped ReadOnlySpan<int> path, out Address target, out FunctionSelector selector, out ABIStatus status)  // Reads a `function` field as EVM target and selector; both `default` on failure.
static bool TryWriteUInt256(this ref ABIWriter writer, uint256 value, out ABIStatus status)  // Writes a `uintN` slot from a `uint256`; `ValueOutOfRange` if it exceeds N bits.
static bool TryWriteInt256(this ref ABIWriter writer, int256 value, out ABIStatus status)  // Writes an `intN` slot from an `int256`; `ValueOutOfRange` if outside N bits.
static bool TryWriteAddress(this ref ABIWriter writer, Address value, out ABIStatus status)  // Writes an `address` slot; a non-EVM `Address` gives `InvalidArgument`.
static bool TryWriteBytes32(this ref ABIWriter writer, Hash32 value, out ABIStatus status)  // Writes a `bytes32` slot from a `Hash32`; other `bytesM` widths give `InvalidArgument`.
static bool TryWriteBytes4(this ref ABIWriter writer, FunctionSelector value, out ABIStatus status)  // Writes a `bytes4` slot from a `FunctionSelector`; other `bytesM` widths give `InvalidArgument`.
static bool TryWriteFunction(this ref ABIWriter writer, Address target, FunctionSelector selector, out ABIStatus status)  // Writes a `function` slot from target and selector; non-EVM target gives `InvalidArgument`.
static bool TryWriteUInt256(this ref ABICallEncoder writer, uint256 value, out ABIStatus status)  // Writes a `uintN` slot from a `uint256`; `ValueOutOfRange` if it exceeds N bits (call encoder).
static bool TryWriteInt256(this ref ABICallEncoder writer, int256 value, out ABIStatus status)  // Writes an `intN` slot from an `int256`; `ValueOutOfRange` if outside N bits (call encoder).
static bool TryWriteAddress(this ref ABICallEncoder writer, Address value, out ABIStatus status)  // Writes an `address` slot; a non-EVM `Address` gives `InvalidArgument` (call encoder).
static bool TryWriteBytes32(this ref ABICallEncoder writer, Hash32 value, out ABIStatus status)  // Writes a `bytes32` slot from a `Hash32`; other `bytesM` widths give `InvalidArgument` (call encoder).
static bool TryWriteBytes4(this ref ABICallEncoder writer, FunctionSelector value, out ABIStatus status)  // Writes a `bytes4` slot from a `FunctionSelector`; other `bytesM` widths give `InvalidArgument` (call encoder).
static bool TryWriteFunction(this ref ABICallEncoder writer, Address target, FunctionSelector selector, out ABIStatus status)  // Writes a `function` slot from target and selector; non-EVM target gives `InvalidArgument` (call encoder).
static bool TryWriteUInt256(this ref ABIMeasurer writer, uint256 value, out ABIStatus status)  // Measures a `uintN` slot from a `uint256`; `ValueOutOfRange` if it exceeds N bits (measurer).
static bool TryWriteInt256(this ref ABIMeasurer writer, int256 value, out ABIStatus status)  // Measures an `intN` slot from an `int256`; `ValueOutOfRange` if outside N bits (measurer).
static bool TryWriteAddress(this ref ABIMeasurer writer, Address value, out ABIStatus status)  // Measures an `address` slot; a non-EVM `Address` gives `InvalidArgument` (measurer).
static bool TryWriteBytes32(this ref ABIMeasurer writer, Hash32 value, out ABIStatus status)  // Measures a `bytes32` slot from a `Hash32`; other `bytesM` widths give `InvalidArgument` (measurer).
static bool TryWriteBytes4(this ref ABIMeasurer writer, FunctionSelector value, out ABIStatus status)  // Measures a `bytes4` slot from a `FunctionSelector`; other `bytesM` widths give `InvalidArgument` (measurer).
static bool TryWriteFunction(this ref ABIMeasurer writer, Address target, FunctionSelector selector, out ABIStatus status)  // Measures a `function` slot from target and selector; non-EVM target gives `InvalidArgument` (measurer).
```

### ABITypeKind

Kind of an ABI type node.

`enum ABITypeKind : byte`

```csharp
UInt = 0  // Unsigned integer `uintN`.
Int = 1  // Signed integer `intN`.
Address = 2  // 20-byte `address`.
Bool = 3  // `bool`.
FixedBytes = 4  // Fixed-length `bytesM`.
Function = 5  // `function`: 20-byte address plus 4-byte selector.
Fixed = 6  // Signed fixed-point `fixedMxN`.
UFixed = 7  // Unsigned fixed-point `ufixedMxN`.
Bytes = 8  // Dynamic `bytes`.
String = 9  // Dynamic `string`.
Tuple = 10  // Tuple of members.
FixedArray = 11  // Fixed-length array `T[k]`.
DynamicArray = 12  // Dynamic array `T[]`.
```

### ABIWriteFrame

Opaque caller-allocated scratch element used by `ABIWriter` and `ABICallEncoder`.

`struct ABIWriteFrame`

- No public members; scratch memory must not overlap the destination.

### ABIWriter

Stack-only writer that encodes one argument tuple (no selector) into a caller buffer, following the schema.

`ref struct ABIWriter`

Guide: [writing](abi-api.md#writing)

- Supply values in declaration order. Any failure, including an early `TryFinish`, faults the writer permanently.
- Supplying more values than a container holds gives `ElementLimitExceeded`; source spans must not overlap the destination.
- `TryBegin` needs min(`MaxValueDepth`, schema's tuple/array nesting including root) frames, even for containers never opened.
- Scratch is exclusively borrowed; reusing it in another `TryBegin` invalidates the earlier writer. Struct copies share state.
- A faulted or unfinished destination may be partly written and is not a valid document; `default` is unusable.
- A value or container that does not match the next slot's kind gives `TypeMismatch`.

```csharp
static bool TryBegin(ABISchema schema, Span<byte> destination, Span<ABIWriteFrame> scratch, scoped in ABIEncodeLimits limits, out ABIWriter writer, out ABIStatus status)  // Opens a writer without writing; false for a null schema, invalid limits or overlapping scratch (`InvalidArgument`), too few frames (`InsufficientScratch`), or a root head larger than `MaxEncodedBytes` (`InputTooLarge`) or than `destination` (`InsufficientDestination`).
bool TryFinish(out int bytesWritten, out ABIStatus status)  // Completes the document and returns its byte length; 0 on failure, which faults the writer.
```

### ABIFunctionSchema

Immutable compiled function: name, canonical signature, selector and input schema.

`sealed class ABIFunctionSchema`

- Created only by `ABISchemaCompiler`; shareable across threads.

```csharp
string Name { get; }  // Function name.
string CanonicalSignature { get; }  // Name plus canonical argument tuple, the text that was hashed.
uint Selector { get; }  // First four bytes of Keccak-256 of the signature, as a big-endian `uint`.
FunctionSelector FunctionSelector { get; }  // The same selector as a `FunctionSelector` value.
ABISchema InputSchema { get; }  // Compiled argument tuple schema.
string ToString()  // Returns `CanonicalSignature`.
```

### ABISchema

Immutable compiled schema of one argument tuple.

`sealed class ABISchema`

- Created only by `ABISchemaCompiler`; shareable across threads.

```csharp
string CanonicalType { get; }  // Canonical tuple text such as `(address,uint256)`, with aliases expanded.
int ArgumentCount { get; }  // Number of top-level members.
bool IsDynamic { get; }  // True when any member is dynamically sized.
string ToString()  // Returns `CanonicalType`.
```

### ABISchemaCompiler

Static compiler from definitions or signature text to immutable schemas.

`static class ABISchemaCompiler`

Guide: [schemas](abi-api.md#schemas)

- Reports failures through `ABISchemaError` rather than exceptions; outputs are null on failure. It allocates.

```csharp
static bool TryCompileArguments(ABITupleDefinition definition, in ABICompileLimits limits, out ABISchema? schema, out ABISchemaError error)  // Compiles a tuple definition into an `ABISchema`; false with `error` on any invalid type or limit.
static bool TryCompileFunction(string name, ABITupleDefinition arguments, in ABICompileLimits limits, out ABIFunctionSchema? function, out ABISchemaError error)  // Validates the ASCII identifier name, compiles the arguments and derives the selector.
static bool TryCompileFunctionSignature(string signature, in ABICompileLimits limits, out ABIFunctionSchema? function, out ABISchemaError error)  // Parses and compiles text such as `transfer(address,uint256)`; no whitespace or parameter names.
```

### ABISchemaErrorReason

Specific cause of a schema parse or compile failure, with its `ABIStatus`.

`enum ABISchemaErrorReason : byte`

```csharp
None = 0  // No error (`Success`).
NullArgument = 1  // A required argument was null (`InvalidArgument`).
InvalidLimits = 2  // Compile limits are invalid (`InvalidArgument`).
Cycle = 3  // A tuple definition contains itself (`InvalidSchema`).
InvalidWidth = 4  // Integer or fixed-point width is not a multiple of 8 in 8 to 256 (`InvalidSchema`).
InvalidFixedBytesLength = 5  // `bytesM` length is outside 1 to 32 (`InvalidSchema`).
InvalidFixedPrecision = 6  // Fixed-point decimals are outside 1 to 80, or overflow while parsing (`InvalidSchema`).
NegativeArrayLength = 7  // Fixed array length is negative (`InvalidSchema`).
ZeroLengthFixedArray = 8  // Fixed array length is zero (`UnsupportedSchema`).
TooManySchemaNodes = 9  // Schema exceeds `MaxSchemaNodes` (`ElementLimitExceeded`).
SchemaTooDeep = 10  // Depth exceeds `MaxSchemaDepth` or the parser's 32 (`DepthLimitExceeded`).
TupleTooWide = 11  // Tuple exceeds `MaxTupleElements` (`ElementLimitExceeded`).
FixedArrayTooLong = 12  // Fixed array exceeds `MaxFixedArrayElements` (`ElementLimitExceeded`).
StaticSizeLimit = 13  // Head or static size exceeds `MaxStaticEncodedBytes` (`ElementLimitExceeded`).
SizeOverflow = 14  // A size or parsed array length exceeds `int` (`ArithmeticOverflow`).
InvalidFunctionName = 15  // Function name is not an ASCII Solidity identifier (`InvalidSchema`).
MalformedSyntax = 16  // Type or signature text is not well formed (`InvalidSchema`).
UnknownType = 17  // Type name is not recognised (`InvalidSchema`).
```

### ABISchemaError

Record explaining why a schema was rejected.

`readonly record struct ABISchemaError : IEquatable<ABISchemaError>`

- `default` is not equal to `None`: its `Path` is null and `TextPosition` 0.

Record value members: `bool Equals(ABISchemaError other)`, `bool Equals(object? obj)`, `int GetHashCode()`, `string ToString()`, `==`, `!=`.

```csharp
ABISchemaError(ABIStatus Status, ABISchemaErrorReason Reason, string Path, int TextPosition)  // Creates an error record.
ABIStatus Status { get; init; }  // Status category.
ABISchemaErrorReason Reason { get; init; }  // Specific cause.
string Path { get; init; }  // Failing node such as `$/1/[]/0`; empty for argument, syntax and name errors.
int TextPosition { get; init; }  // Character index for text parse errors; otherwise -1.
static ABISchemaError None { get; }  // The success value returned by successful parse and compile calls.
void Deconstruct(out ABIStatus Status, out ABISchemaErrorReason Reason, out string Path, out int TextPosition)  // Copies the positional values out in constructor order.
```

### ABITupleDefinition

Mutable ordered list of component types describing a tuple or argument list.

`sealed class ABITupleDefinition`

- Not thread-safe. Compiled schemas are unaffected by later changes.

```csharp
ABITupleDefinition()  // Creates an empty tuple.
ABITupleDefinition(params ABITypeDefinition[] components)  // Copies the components; throws `ArgumentNullException` for a null array or element.
int Count { get; }  // Number of components.
ABITypeDefinition this[int index] { get; }  // Component at `index`; throws `ArgumentOutOfRangeException` if out of range.
ABITupleDefinition Add(ABITypeDefinition component)  // Appends a component and returns this instance; throws `ArgumentNullException` if null.
static bool TryParse(string? text, out ABITupleDefinition? definition, out ABISchemaError error)  // Parses parenthesised text such as `(address,uint256[])`; syntax only, false with `error`.
```

### ABITypeDefinition

Immutable, not-yet-validated description of one ABI type.

`sealed class ABITypeDefinition`

Guide: [schemas](abi-api.md#schemas)

- Factories do not validate widths, scales or lengths; the compiler does.
- Parsed text: aliases `uint`=`uint256`, `int`=`int256`, `fixed`=`fixed128x18`, `ufixed`=`ufixed128x18`; no spaces, names, `tuple` keyword or leading zeros.
- Parsers reject tuple nesting, or array suffixes on one type, beyond 32.

```csharp
ABITypeKind Kind { get; }  // ABI kind.
int Width { get; }  // Bits for integer and fixed-point types, bytes for `bytesM`, otherwise 0.
int Scale { get; }  // Decimal places for fixed-point types, otherwise 0.
int Length { get; }  // Length `k` for `T[k]`, otherwise 0.
ABITypeDefinition? Element { get; }  // Element type for arrays, otherwise null.
ABITupleDefinition? TupleDefinition { get; }  // Component list for tuples, otherwise null.
static ABITypeDefinition Address { get; }  // The `address` type.
static ABITypeDefinition Bool { get; }  // The `bool` type.
static ABITypeDefinition Function { get; }  // The `function` type.
static ABITypeDefinition Bytes { get; }  // The dynamic `bytes` type.
static ABITypeDefinition String { get; }  // The `string` type.
static ABITypeDefinition UInt(int bits)  // Describes `uintN` with N = `bits`, unvalidated.
static ABITypeDefinition Int(int bits)  // Describes `intN` with N = `bits`, unvalidated.
static ABITypeDefinition FixedBytes(int length)  // Describes `bytesM` with M = `length`, unvalidated.
static ABITypeDefinition Fixed(int bits, int scale)  // Describes `fixedMxN` with M = `bits`, N = `scale`, unvalidated.
static ABITypeDefinition UFixed(int bits, int scale)  // Describes `ufixedMxN` with M = `bits`, N = `scale`, unvalidated.
static ABITypeDefinition Tuple(ABITupleDefinition components)  // Describes a tuple referencing, not copying, `components`; throws `ArgumentNullException` if null.
static ABITypeDefinition FixedArray(ABITypeDefinition element, int length)  // Describes `T[length]`; throws `ArgumentNullException` for a null element, length unvalidated.
static ABITypeDefinition DynamicArray(ABITypeDefinition element)  // Describes `T[]`; throws `ArgumentNullException` for a null element.
static bool TryParse(string? text, out ABITypeDefinition? definition, out ABISchemaError error)  // Parses one type from type text (aliases allowed); returns false with `error` set on failure.
```

## ABI EVM adapters

Namespace `EccentricWare.Web3.DataTypes.ABI.EvmAdapters`. Guides: [ABI and signing-policy integration](abi-integration.md), [EVM adapters](abi-api.md#evm-adapters), [security](abi-security.md).

### ContractResolutionStatus

Outcome of `ContractFunctionResolver.TryResolve`.

`enum ContractResolutionStatus : byte`

```csharp
Success = 0  // Exactly one registration matched.
InvalidArgument = 1  // The contract address is not an EVM address.
UnknownContract = 2  // Nothing is registered for this contract on this chain.
UnknownCodeIdentity = 3  // The contract is registered, but not with this code identity.
UnknownFunction = 4  // Contract and code identity are known, but not this selector.
Ambiguous = 5  // More than one registration has this chain, contract, code identity and selector (collision or duplicate).
```

### ContractFunctionResolver

Immutable registry mapping chain, contract, code identity and selector to one descriptor.

`sealed class ContractFunctionResolver`

- Thread-safe; created by `ContractFunctionResolverBuilder`. The code identity is a caller-defined `Hash32`; the library computes none.

```csharp
int Count { get; }  // Number of registrations, duplicates included.
bool TryResolve(ulong chainId, in Address contract, in Hash32 codeIdentity, FunctionSelector selector, out ExecutionDescriptor? descriptor, out ContractResolutionStatus status)  // Returns the single matching descriptor; false with status and null descriptor otherwise.
```

### ContractFunctionResolverBuilder

Collects registrations for a `ContractFunctionResolver`.

`sealed class ContractFunctionResolverBuilder`

- Not thread-safe.

```csharp
ContractFunctionResolverBuilder()  // Creates an empty builder.
ContractFunctionResolverBuilder Add(ulong chainId, Address contract, Hash32 codeIdentity, ExecutionDescriptor descriptor)  // Adds a registration; throws `ArgumentNullException` for null descriptor, `ArgumentException` for non-EVM contract.
ContractFunctionResolver Build()  // Returns an immutable snapshot; later `Add` calls do not affect it.
```

### EvmCodeKind

What an account's code is, as reported by a host.

`enum EvmCodeKind : byte`

```csharp
Unknown = 0  // Not established (the default); consumers fail closed.
Empty = 1  // No code: plain account, precompile or non-existent account.
Contract = 2  // Contract code other than an EIP-7702 delegation indicator.
Delegated = 3  // EIP-7702 delegation indicator pointing at another address.
```

### EvmAccountCode

Code state of one account: unknown, empty, contract identity or EIP-7702 delegation.

`readonly struct EvmAccountCode`

- `default` has kind `Unknown`.

```csharp
static EvmAccountCode Empty { get; }  // An account with no code.
EvmCodeKind Kind { get; }  // Which state this value describes.
Hash32 Identity { get; }  // Code identity; meaningful only for `Contract`.
Address Delegate { get; }  // Delegation target; meaningful only for `Delegated`.
static EvmAccountCode Contract(in Hash32 identity)  // Creates a `Contract` state with the given identity.
static EvmAccountCode DelegatedTo(Address delegateAddress)  // Creates a `Delegated` state; throws `ArgumentException` for a non-EVM address.
```

### EvmAuthorizationOutcome

Result for one EIP-7702 authorisation tuple against the pinned state.

`enum EvmAuthorizationOutcome : byte`

```csharp
None = 0  // Not processed (the default).
Applied = 1  // Valid and last for its authority: its delegation, or clearing, is in effect.
Superseded = 2  // Valid, but a later valid tuple of the same authority replaced it.
WrongChain = 3  // Tuple chain id is neither 0 nor the transaction's; authority not recovered.
NonceOutOfRange = 4  // Tuple nonce is 2^64-1; authority not recovered.
InvalidSignature = 5  // `yParity` is above 1, `r` is outside 1 to n-1, or `s` is outside 1 to n/2 (n being the secp256k1 order); the authority is not recovered.
NotRecoverable = 6  // The host reported that no public key recovers from the signature.
AuthorityHasCode = 7  // Authority holds contract code that is not a delegation indicator.
NonceMismatch = 8  // Tuple nonce differs from the authority's expected nonce.
```

### EvmAuthorizationStatus

Overall result of `EvmAuthorizationProcessor.TryProcess`.

`enum EvmAuthorizationStatus : byte`

```csharp
Success = 0  // Every tuple has an outcome, or there were none.
InvalidArgument = 1  // Default transaction view, non-EVM sender, or envelope bytes changed since reading.
DestinationTooSmall = 2  // Destination is shorter than `AuthorizationCount`.
RecoveryUnavailable = 3  // Host returned `Unavailable`, an undefined value, or a non-EVM authority.
AccountStateUnavailable = 4  // Host could not supply an authority's code (false or `Unknown`) or nonce.
```

### EvmAuthorityRecovery

Host's answer to a signature-recovery request.

`enum EvmAuthorityRecovery : byte`

```csharp
Unavailable = 0  // Recovery could not be performed (the default); processing fails.
Recovered = 1  // Recovery succeeded; `authority` is the signer.
NotRecoverable = 2  // The signature recovers no key; the tuple is skipped.
```

### IEvmAuthorizationHost

Caller-implemented signature recovery and pinned account state for EIP-7702 processing.

`interface IEvmAuthorizationHost`

- Host exceptions propagate. All answers must describe the state the transaction will execute against.

```csharp
EvmAuthorityRecovery RecoverAuthority(in Hash32 signingHash, byte yParity, in uint256 r, in uint256 s, out Address authority)  // Recovers the signer of `signingHash`, computed by the processor; parity and `r`/`s` bounds are pre-checked.
bool TryGetNonce(ulong chainId, in Address account, out ulong nonce)  // Returns the account's pinned nonce, false if unknown; skipped for sender and already-applied authorities.
bool TryGetCode(ulong chainId, in Address account, out EvmAccountCode code)  // Returns the account's pinned code, or false if unknown.
```

### EvmAuthorization

One EIP-7702 authorisation tuple with recovered authority and outcome.

`readonly struct EvmAuthorization`

- Only the processor creates processed entries; `default` has outcome `None`.

```csharp
int Index { get; }  // Position in the authorisation list.
uint256 ChainId { get; }  // Chain id stated by the tuple; 0 means any chain.
Address DelegateAddress { get; }  // Delegation target; the zero address clears the delegation.
ulong Nonce { get; }  // Authority nonce stated by the tuple.
byte YParity { get; }  // Signature y parity as stated; only 0 or 1 is valid.
uint256 R { get; }  // Signature `r`.
uint256 S { get; }  // Signature `s`.
Address Authority { get; }  // Recovered signer; `default` (zero address) unless `IsRecovered`.
EvmAuthorizationOutcome Outcome { get; }  // What became of the tuple.
ulong AuthorityNonce { get; }  // Nonce checked against for `Applied`, `Superseded` or `NonceMismatch`; otherwise 0.
bool IsPending { get; }  // True for a `NonceMismatch` tuple of an authority other than the sender whose `Nonce` is above `AuthorityNonce`.
bool IsRecovered { get; }  // True when `Applied`, `Superseded`, `AuthorityHasCode` or `NonceMismatch`, so an authority is named.
bool ClearsDelegation { get; }  // True when `DelegateAddress` is zero, including for `default`.
```

### EvmAuthorizationProcessor

Evaluates a transaction's EIP-7702 authorisation list against host-reported state.

`static class EvmAuthorizationProcessor`

Guide: [EIP-7702](abi-integration.md#eip-7702-transactions)

- Tuples are processed in list order; the sender's nonce counts as transaction nonce plus one. No state is modified.
- `sender` is taken on trust and is not checked against the transaction signature.

```csharp
static bool TryProcess<THost>(scoped in EvmTransactionView transaction, Address sender, ref THost host, Span<EvmAuthorization> destination, out int written, out EvmAuthorizationStatus status) where THost : IEvmAuthorizationHost, allows ref struct  // Writes one entry per tuple; `written` is 0 on failure. Refusals before processing (invalid view, non-EVM sender, destination too small) leave `destination` untouched; failures during processing, including `InvalidArgument` for envelope bytes changed since reading, clear its first `AuthorizationCount` entries.
```

### EvmTransactionType

EIP-2718 transaction type.

`enum EvmTransactionType : byte`

```csharp
Legacy = 0  // Legacy RLP transaction.
Eip2930 = 1  // Type 0x01 access-list transaction.
Eip1559 = 2  // Type 0x02 fee-market transaction.
Eip4844 = 3  // Type 0x03 blob transaction.
Eip7702 = 4  // Type 0x04 set-code transaction.
```

### EvmTransactionForm

Which byte form the caller says the envelope is in.

`enum EvmTransactionForm : byte`

- The `default` value is `SignedTransaction`.

```csharp
SignedTransaction = 0  // Includes signature fields.
SigningPayload = 1  // Unsigned payload that a signer hashes.
```

### EvmTransactionKind

What a transaction does with its data.

`enum EvmTransactionKind : byte`

```csharp
None = 0  // Invalid view (the default).
FunctionCall = 1  // Has a `to` address and at least four data bytes.
ContractCreation = 2  // Empty `to`: data is initcode.
ValueTransfer = 3  // Has a `to` address and no data, whatever the value.
Fallback = 4  // Has a `to` address and one to three data bytes.
```

### EvmTransactionStatus

Result of `RLPCalldataAdapter.TryRead`.

`enum EvmTransactionStatus : byte`

```csharp
Success = 0  // The envelope was accepted.
InvalidArgument = 1  // Limits are invalid or `form` is undefined.
EmptyEnvelope = 2  // The envelope is empty.
UnsupportedType = 3  // First byte is 0x00 to 0x7f but not type 1 to 4.
MalformedRlp = 4  // Body is not a canonical RLP list within the RLP limits.
WrongFieldCount = 5  // Field count does not fit the type and declared form.
InvalidChainId = 6  // Chain id field is not a canonical 64-bit integer.
InvalidNonce = 7  // Nonce is non-canonical, not an integer field, or at least 2^64-1.
InvalidTo = 8  // `to` is a list or is neither empty nor 20 bytes, or it is empty in a type 3 or 4 transaction, which cannot create contracts.
InvalidValue = 9  // Value is not a canonical 256-bit integer.
InvalidData = 10  // The data field is a list.
InvalidSignature = 11  // A signature field is malformed (a list, a non-canonical integer or too wide), parity or legacy `v` is invalid, `r` or `s` is out of bounds (`s` above half the curve order is rejected), or an EIP-155 signing payload has non-zero placeholders.
InvalidField = 12  // Another field, such as gas, fees, access list or the blob hash list, has the wrong RLP kind.
InvalidAuthorizationList = 13  // Authorisation list is not a list, is empty, or holds a malformed tuple.
InvalidBlobHashes = 14  // The blob hash list is empty, or holds an entry that is not a 32-byte string starting with 0x01.
```

### EvmTransactionView

Stack-only validated view of a transaction envelope.

`readonly ref struct EvmTransactionView`

- Borrows the envelope: `Data` and ranges refer to those bytes. `default` is invalid.
- Does not expose the sender, signature, gas, fee, access-list or blob fields.
- The envelope must stay unchanged while the view is used.

```csharp
bool IsValid { get; }  // True when produced by a successful read; false for `default`.
EvmTransactionType Type { get; }  // Transaction type.
EvmTransactionForm Form { get; }  // Declared byte form.
EvmTransactionKind Kind { get; }  // Classification of `to` and data.
ulong? ChainId { get; }  // Stated chain id; null for pre-EIP-155 legacy, and not compared with any expected chain.
ulong Nonce { get; }  // Stated nonce.
Address To { get; }  // Recipient; for creation the zero address, so check `Kind`.
uint256 Value { get; }  // Transferred value in wei.
ReadOnlySpan<byte> Data { get; }  // Calldata or initcode, aliasing the envelope.
ABIRange DataRange { get; }  // Position of `Data` within the whole envelope, type byte included.
int AuthorizationCount { get; }  // Number of EIP-7702 tuples: at least 1 for type 4, otherwise 0.
bool TryGetFunctionCalldata(out ReadOnlySpan<byte> calldata)  // Returns the data only when `Kind` is `FunctionCall`; otherwise false and empty.
bool TryMapCalldataRange(ABIRange calldataRange, out ABIRange envelopeRange)  // Converts a data-relative range to envelope coordinates; false for invalid view or out of bounds.
```

### ExecutionKind

How a described function executes calls taken from its arguments.

`enum ExecutionKind : byte`

```csharp
NoNestedCalls = 0  // Executes no argument-encoded call; `bytes` stay opaque.
NestedCalls = 1  // Executes the calls described by rules.
Undescribed = 2  // Executes calls rules cannot describe; the walker refuses it.
```

### NestedCallMode

EVM call type of a nested call.

`enum NestedCallMode : byte`

```csharp
Call = 0  // `CALL`: runs in the target's context and may move value.
DelegateCall = 1  // `DELEGATECALL`: runs in the caller's context, inheriting sender and value.
```

### ExecutionDescriptorError

Why `ExecutionDescriptor.TryCreateNested` refused its input.

`enum ExecutionDescriptorError : byte`

```csharp
None = 0  // No error.
InvalidArgument = 1  // Null function, null rule or empty rule list.
InvalidCalldataPath = 2  // Calldata path is invalid or does not reach `bytes`.
InvalidTargetPath = 3  // Target path is invalid or does not reach `address`.
InvalidValuePath = 4  // Value path is invalid or does not reach `uintN`.
InvalidOperationPath = 5  // Operation path is invalid or does not reach `uintN`.
InconsistentEachElement = 6  // Target, value or operation path uses `EachElement` but the calldata path does not.
```

### NestedCallRule

Immutable description of where one family of child calls gets calldata, target, value and type.

`sealed class NestedCallRule`

- Paths are `ABIData` paths. Factories copy them without validation; `ExecutionDescriptor.TryCreateNested` validates.
- `EachElement` may occur once per path at an array step; iterated arrays must have equal length.

```csharp
const int EachElement = -1  // Path marker meaning every element of the array at that step.
ReadOnlySpan<int> CalldataPath { get; }  // Path to the child's `bytes` calldata.
bool TargetsSelf { get; }  // True when the target is the caller's own context address.
ReadOnlySpan<int> TargetPath { get; }  // Path to the target address; empty when `TargetsSelf`.
bool HasValuePath { get; }  // True when value is read from an argument.
ReadOnlySpan<int> ValuePath { get; }  // Path to the value argument; empty without one.
bool HasOperationPath { get; }  // True when the call type is read from an argument.
ReadOnlySpan<int> OperationPath { get; }  // Path to the operation argument; empty without one.
NestedCallMode Mode { get; }  // Fixed call type, used when there is no operation path.
static NestedCallRule DelegateCallToSelf(ReadOnlySpan<int> calldataPath)  // Creates a `DELEGATECALL` to the caller itself, with no target or value path.
static NestedCallRule Call(ReadOnlySpan<int> targetPath, ReadOnlySpan<int> calldataPath)  // Creates a `CALL` with zero value to an argument-supplied target.
static NestedCallRule CallWithValue(ReadOnlySpan<int> targetPath, ReadOnlySpan<int> calldataPath, ReadOnlySpan<int> valuePath)  // Creates a `CALL` with argument-supplied target and value.
static NestedCallRule CallOrDelegateCall(ReadOnlySpan<int> targetPath, ReadOnlySpan<int> calldataPath, ReadOnlySpan<int> valuePath, ReadOnlySpan<int> operationPath)  // Creates a rule where operation 0 means `CALL` and 1 means `DELEGATECALL`; the walk fails on any other operation, or on `DELEGATECALL` with a non-zero value argument.
```

### ExecutionDescriptor

Immutable trusted statement of a function's schema and nested-call behaviour.

`sealed class ExecutionDescriptor`

- The library cannot verify the claim: a wrong descriptor makes the walker miss or invent calls.

```csharp
ABIFunctionSchema Function { get; }  // Described function.
ExecutionKind Kind { get; }  // Execution behaviour.
ReadOnlySpan<NestedCallRule> Rules { get; }  // Rules in application order; empty unless `Kind` is `NestedCalls`.
static ExecutionDescriptor NoNestedCalls(ABIFunctionSchema function)  // Describes a function with no nested calls; throws `ArgumentNullException` if null.
static ExecutionDescriptor Undescribed(ABIFunctionSchema function)  // Describes a function the walker must refuse; throws `ArgumentNullException` if null.
static bool TryCreateNested(ABIFunctionSchema function, ReadOnlySpan<NestedCallRule> rules, out ExecutionDescriptor? descriptor, out ExecutionDescriptorError error, out int ruleIndex)  // Validates rule paths against the schema; false gives `error` and `ruleIndex` (-1 if unattributed).
```

### NestedCall

One resolved and validated call passed to the host's policy.

`readonly struct NestedCall`

```csharp
int Index { get; }  // Pre-order position; the transaction's call is 0.
int ParentIndex { get; }  // Index of the calling entry; -1 for the root.
int Depth { get; }  // Nesting depth; 0 for the root.
ulong ChainId { get; }  // Chain resolved against.
NestedCallMode Mode { get; }  // `CALL` or `DELEGATECALL`; the root is `CALL`.
Address TargetAddress { get; }  // Address the call names.
Address CodeAddress { get; }  // Address whose code runs: the target or its EIP-7702 delegate.
bool IsDelegated { get; }  // True when the target's code runs through EIP-7702 delegation.
Address ContextAddress { get; }  // `address(this)` for the running code.
Address Sender { get; }  // `msg.sender` for the running code.
uint256 Value { get; }  // `msg.value`; inherited rather than transferred under `DELEGATECALL`.
bool TransfersValue { get; }  // True for every `CALL`, including one with zero `Value`; false for `DELEGATECALL`.
Hash32 CodeIdentity { get; }  // Code identity reported by the host and matched in the registry.
ExecutionDescriptor Descriptor { get; }  // Matched execution descriptor.
ABIFunctionSchema Function { get; }  // Matched function schema.
ABIRange CalldataRange { get; }  // This call's bytes within the transaction calldata, whose byte 0 is the root selector.
```

### NestedCallLimits

Call-count and depth bounds for one walk.

`readonly record struct NestedCallLimits : IEquatable<NestedCallLimits>`

- `default` is invalid because `MaxCalls` is 0.

Record value members: `bool Equals(NestedCallLimits other)`, `bool Equals(object? obj)`, `int GetHashCode()`, `string ToString()`, `==`, `!=`.

```csharp
const int HardMaxDepth = 16  // Highest permitted `MaxDepth`.
NestedCallLimits(int MaxCalls, int MaxDepth)  // Creates limits without validating them.
int MaxCalls { get; init; }  // Maximum calls validated, the root included.
int MaxDepth { get; init; }  // Maximum nesting depth; 0 allows only the root.
static NestedCallLimits Default { get; }  // 256 calls and depth 8.
bool IsValid { get; }  // True when `MaxCalls` is positive and `MaxDepth` is 0 to 16.
void Deconstruct(out int MaxCalls, out int MaxDepth)  // Copies the positional values out in constructor order.
```

### NestedCallStatus

Why a walk succeeded or was refused; every non-`Success` value is a denial.

`enum NestedCallStatus : byte`

```csharp
Success = 0  // Every reached call was validated and allowed.
InvalidArgument = 1  // `sender` or `to` is not an EVM address.
NotAFunctionCall = 2  // Transaction is not a `FunctionCall` (or default view), or a call has under four bytes.
MissingChainId = 3  // Transaction has no chain id.
AuthorizationsNotProcessed = 4  // Authorisation entries are missing or do not match this transaction, sender, nonce and chain.
UnsettledDelegation = 5  // An account's code at inclusion depends on its nonce (pending tuple or sponsored re-delegation).
CodeIdentityUnavailable = 6  // Host returned false or `Unknown` for an account's code.
NoCode = 7  // The target, or its delegate, has no code.
ChainedDelegation = 8  // The delegate is itself delegated; only one hop is followed.
UnknownContract = 9  // Code address has no registration on this chain.
UnknownCodeIdentity = 10  // Code address is registered, but not with this code identity.
UnknownFunction = 11  // No registered function has this selector.
AmbiguousFunction = 12  // Selector matches more than one registration.
MalformedCalldata = 13  // Calldata failed strict ABI validation; see `DecodeStatus`.
UndescribedExecution = 14  // The function is registered as `Undescribed`.
DescriptorMismatch = 15  // A rule path could not be read, or iterated arrays differ in length.
UnsupportedCallMode = 16  // The operation argument is above 1, or a `DELEGATECALL` has a non-zero value argument.
DepthLimitExceeded = 17  // A child call would exceed `MaxDepth`.
CallLimitExceeded = 18  // The next call would exceed `MaxCalls`.
DeniedByHost = 19  // The host's `Allows` returned false.
```

### NestedCallWalkResult

Outcome of a walk.

`readonly record struct NestedCallWalkResult : IEquatable<NestedCallWalkResult>`

Record value members: `bool Equals(NestedCallWalkResult other)`, `bool Equals(object? obj)`, `int GetHashCode()`, `string ToString()`, `==`, `!=`.

```csharp
NestedCallWalkResult(NestedCallStatus Status, int CallCount, ABIStatus DecodeStatus, ABIRange FailedCalldataRange)  // Creates a result record.
NestedCallStatus Status { get; init; }  // `Success` or the first failure.
int CallCount { get; init; }  // Calls the host allowed before the walk ended.
ABIStatus DecodeStatus { get; init; }  // The ABI status behind `MalformedCalldata` or `DescriptorMismatch`, otherwise `Success`.
ABIRange FailedCalldataRange { get; init; }  // The failing call's calldata, root included (parent's for `DescriptorMismatch`, `UnsupportedCallMode`, `DepthLimitExceeded`); `default` on success or pre-traversal refusal (bad `sender`/`to`, not a function call, no chain id, unprocessed authorisations).
void Deconstruct(out NestedCallStatus Status, out int CallCount, out ABIStatus DecodeStatus, out ABIRange FailedCalldataRange)  // Copies the positional values out in constructor order.
```

### INestedCallHost

Caller-implemented code source and policy for a walk.

`interface INestedCallHost`

- Exceptions propagate out of `TryWalk`.

```csharp
bool TryGetCode(ulong chainId, in Address account, out EvmAccountCode code)  // Returns the account's code before the transaction (for the raw-calldata `TryWalk`, the code in effect when the call runs); false or `Unknown` stops the walk.
bool Allows(in NestedCall nestedCall, scoped in ABICallData calldata)  // Approves or denies one resolved call; `calldata` is valid only until `Allows` returns.
```

### NestedCallWalker

Resolves, validates and policy-checks a call and every nested call its descriptors declare.

`sealed class NestedCallWalker`

Guide: [adapters](abi-integration.md#the-adapters)

- Thread-safe. Depth-first, parent before children, rules then elements in order; stops at the first failure.
- Sees only declared calls; it is not a simulator. Returns true only for `Success`.
- A delegated target is resolved in the registry under the delegate's address and code identity.

```csharp
NestedCallWalker(ContractFunctionResolver resolver, NestedCallLimits limits, ABIDecodeLimits decodeLimits)  // Throws `ArgumentNullException` for null resolver, `ArgumentException` for invalid limits.
bool TryWalk<THost>(scoped in EvmTransactionView transaction, Address sender, ref THost host, out NestedCallWalkResult result) where THost : INestedCallHost, allows ref struct  // Walks a transaction without an authorisation list; type 4 gives `AuthorizationsNotProcessed`.
bool TryWalk<THost>(scoped in EvmTransactionView transaction, Address sender, ReadOnlySpan<EvmAuthorization> authorizations, ref THost host, out NestedCallWalkResult result) where THost : INestedCallHost, allows ref struct  // Walks a transaction applying its processed authorisation list, which must match sender and envelope.
bool TryWalk<THost>(ulong chainId, Address sender, Address to, uint256 value, ReadOnlySpan<byte> calldata, ref THost host, out NestedCallWalkResult result) where THost : INestedCallHost, allows ref struct  // Walks raw calldata with explicit context and no envelope; no authorisation list is applied, so the host's code must be the code in effect when the call runs.
```

### RLPCalldataAdapter

Static reader that validates a transaction envelope into an `EvmTransactionView`.

`static class RLPCalldataAdapter`

Guide: [adapters](abi-integration.md#the-adapters)

- Accepts legacy and types 1 to 4; a blob transaction with its sidecar wrapper is rejected (`WrongFieldCount`).
- Gas, fee and access-list fields are checked only for canonical RLP and list-or-string kind. The sender is not recovered.

```csharp
static bool TryRead(ReadOnlySpan<byte> envelope, EvmTransactionForm form, scoped in RLPDecodeLimits limits, out EvmTransactionView transaction, out EvmTransactionStatus status)  // Reads a transaction zero-copy; false with a status and default view; RLP limit breaches give `MalformedRlp`.
```

## Comparers

Namespace `EccentricWare.Web3.DataTypes.Comparers`. `docs/` has no guide for these.

### Int256Comparer

Singleton equality and signed numeric ordering comparer for `int256`.

`sealed class Int256Comparer : IEqualityComparer<int256>, IComparer<int256>`

- No public constructor; stateless and thread-safe through `Instance`.
- Hash codes are randomised per process, so never persist them.

```csharp
static readonly Int256Comparer Instance  // The shared comparer instance.
bool Equals(int256 x, int256 y)  // Returns true when two `int256` values, passed by value, are equal.
int GetHashCode(int256 obj)  // Returns the `int256` value's hash code, which differs between processes.
int Compare(int256 x, int256 y)  // Compares two by-value `int256` operands in signed numeric order; negative means `x` is smaller.
static bool Equals(in int256 x, in int256 y)  // Tests two `int256` values for equality, passing both by read-only reference.
static int Compare(in int256 x, in int256 y)  // Compares two `int256` values in signed numeric order, passing both by read-only reference.
```

### UInt256Comparer

Singleton equality and unsigned numeric ordering comparer for `uint256`.

`sealed class UInt256Comparer : IEqualityComparer<uint256>, IComparer<uint256>`

- No public constructor; stateless and thread-safe through `Instance`.
- Hash codes are randomised per process, so never persist them.

```csharp
static readonly UInt256Comparer Instance  // The shared comparer instance.
bool Equals(uint256 x, uint256 y)  // Returns true when two `uint256` values, passed by value, are equal.
int GetHashCode(uint256 obj)  // Returns the `uint256` value's hash code, which differs between processes.
int Compare(uint256 x, uint256 y)  // Compares two by-value `uint256` operands in unsigned numeric order; negative means `x` is smaller.
static bool Equals(in uint256 x, in uint256 y)  // Tests two `uint256` values for equality, passing both by read-only reference.
static int Compare(in uint256 x, in uint256 y)  // Compares two `uint256` values in unsigned numeric order, passing both by read-only reference.
```

## Utilities

Namespace `EccentricWare.Web3.DataTypes.Utils`. `docs/` has no guide for these.

### AddressBulkMatcher

Bulk membership helpers for spans of `Address`.

`static class AddressBulkMatcher`

- Matching compares both address family and bytes.

```csharp
static bool ContainsLinear(ReadOnlySpan<Address> haystack, Address needle)  // Linearly scans `haystack` and returns true if `needle` is present.
static int Match(AddressSet set, ReadOnlySpan<Address> probes, Span<int> matchedProbeIndices)  // Writes ascending indices of probes in `set`; stops when full; returns the count; null `set` throws.
```

### AddressSet

Immutable hash set of `Address` values.

`sealed class AddressSet`

- Safe for concurrent reads; no members add or remove entries.
- Family and bytes both count: an EVM and a Solana address never match.

```csharp
int Count { get; }  // Number of distinct addresses stored.
static AddressSet Build(ReadOnlySpan<Address> addresses, double loadFactor = 0.72)  // Builds a de-duplicated copy; `ArgumentOutOfRangeException` if `loadFactor` is NaN or outside 0.50-0.90, or the addresses exceed a 2^30-slot table.
bool Contains(in Address address)  // Returns true if the address is in the set.
```

### Keccak256

Ethereum Keccak-256 (original padding, not NIST SHA3-256).

`static class Keccak256`

- Stateless and thread-safe.

```csharp
static void ComputeHash(ReadOnlySpan<byte> input, Span<byte> hash32)  // Writes the digest of `input` to `hash32`; throws `ArgumentException` unless `hash32` is exactly 32 bytes.
```

### UInt256BulkSimd

Linear searches over spans of `uint256`, using AVX2 when available.

`static class UInt256BulkSimd`

```csharp
static int IndexOf(ReadOnlySpan<uint256> haystack, in uint256 needle)  // Returns the index of the first element equal to `needle`, or -1.
static int CountEquals(ReadOnlySpan<uint256> haystack, in uint256 needle)  // Returns the number of elements equal to `needle`.
static int FindAllEquals(ReadOnlySpan<uint256> haystack, in uint256 needle, Span<int> destinationIndices)  // Writes matching indices in ascending order until `destinationIndices` is full; returns the count written.
static bool Contains(ReadOnlySpan<uint256> haystack, in uint256 needle)  // Returns true if any element equals `needle`.
```

## ByteUtils

Namespace `EccentricWare.Web3.DataTypes.Utils`. Low-level parsing and formatting helpers. `docs/` has no guide for it.

### ByteUtils

Low-level hex, decimal, Base58, Base64 and limb helpers.

`static class ByteUtils`

- "Hex digits" exclude any `0x` prefix.
- `u0` to `u3` are least to most significant, except `BigEndian` members, where `u0Msb` is most significant.
- Trimming and unquoting members return slices of the input, not copies.

```csharp
static ReadOnlySpan<byte> HexBytesLower { get; }  // The 16-byte lowercase hex alphabet in ASCII.
static ReadOnlySpan<byte> HexBytesUpper { get; }  // The 16-byte uppercase hex alphabet in ASCII.
static ulong Pow10U64(int exponent)  // Returns 10 to the power `exponent` (0 to 19); otherwise throws `IndexOutOfRangeException`.
static int GetByteCount(ulong value)  // Returns the number of significant bytes in `value`; zero gives 0.
static ReadOnlySpan<char> TrimAsciiWhitespace(ReadOnlySpan<char> s)  // Trims only space, tab, CR and LF from both ends of characters.
static ReadOnlySpan<byte> TrimAsciiWhitespaceUtf8(ReadOnlySpan<byte> s)  // Trims only space, tab, CR and LF from both ends of UTF-8 bytes.
static bool TryTrimHexPrefix(ReadOnlySpan<char> s, out ReadOnlySpan<char> hexDigits)  // Strips `0x`/`0X` from characters; without a prefix returns false and an empty `hexDigits`.
static bool TryTrimHexPrefixUtf8(ReadOnlySpan<byte> utf8, out ReadOnlySpan<byte> hexDigits)  // Strips `0x`/`0X` from UTF-8; without a prefix returns false and an empty `hexDigits`.
static int ParseHexNibble(char c)  // Returns the 0 to 15 value of a hex character, or -1.
static int ParseHexNibbleUtf8(byte b)  // Returns the 0 to 15 value of an ASCII hex byte, or -1.
static bool TryParseHexUInt32Utf8Fixed8(ReadOnlySpan<byte> hex8Utf8, out uint value)  // Parses exactly 8 UTF-8 hex digits into a `uint`; false gives 0.
static bool TryParseHexUInt32CharsFixed8(ReadOnlySpan<char> hex8, out uint value)  // Parses exactly 8 hex characters into a `uint`; false gives 0.
static bool TryParseHexUInt32Utf8(ReadOnlySpan<byte> hexDigitsUtf8, out uint value)  // Parses 1 to 8 UTF-8 hex digits into a `uint`; false gives 0.
static void WriteHexUInt32CharsFixed8(Span<char> destination8, uint value, bool uppercase)  // Writes exactly 8 hex characters; throws `ArgumentException` unless the destination length is 8.
static void WriteHexUInt32Utf8Fixed8(Span<byte> destination8, uint value, bool uppercase)  // Writes exactly 8 UTF-8 hex digits; throws `ArgumentException` unless the destination length is 8.
static bool TryParseHexUInt64Utf8Variable(ReadOnlySpan<byte> hexDigits, out ulong value)  // Parses 1 to 16 UTF-8 hex digits into a `ulong`; false gives 0.
static bool TryParseHexUInt64CharsVariable(ReadOnlySpan<char> hexDigits, out ulong value)  // Parses 1 to 16 hex characters into a `ulong`; false gives 0.
static bool TryParseHexUInt64CharsFixed16(ReadOnlySpan<char> hex16, out ulong value)  // Parses exactly 16 hex characters into a `ulong`; false gives 0.
static bool TryParseHexUInt64Utf8Fixed16(ReadOnlySpan<byte> hex16Utf8, out ulong value)  // Parses exactly 16 UTF-8 hex digits into a `ulong`; false gives 0.
static void WriteHexUInt64(Span<char> destination, ulong value, bool uppercase)  // Writes exactly 16 hex characters; throws `ArgumentException` unless the destination length is 16.
static void WriteHexUInt64Utf8(Span<byte> destination, ulong value, ReadOnlySpan<byte> alphabet)  // Writes 16 bytes using `alphabet` (16 entries); destination must be exactly 16 or `ArgumentException`.
static bool IsAllHexUtf8(ReadOnlySpan<byte> utf8)  // Returns true if every byte is an ASCII hex digit, including for empty input.
static bool TryDecodeBase64Utf8(ReadOnlySpan<byte> utf8, Span<byte> destination, out int bytesWritten)  // Decodes standard or URL-safe Base64; empty input or a short destination fails, as does URL-safe or unpadded input over 256 bytes, but whitespace-only input succeeds with 0 bytes.
static bool TryDecodeBase58To32(ReadOnlySpan<byte> utf8, Span<byte> destination32)  // Decodes non-canonical Base58 (leading `1`s ignored); returns false with zeroed output for empty, invalid or over-256-bit input, and throws `ArgumentException` unless `destination32` is exactly 32 bytes.
static ReadOnlySpan<byte> AsReadOnlyBytes<T>(in T value) where T : unmanaged  // Returns the value's native in-memory bytes, including any padding, as an aliasing span, not a copy.
static Vector256<byte> ReadVector256(ReadOnlySpan<byte> bytes32)  // Loads the first 32 bytes as a vector; shorter input throws `ArgumentException`.
static ReadOnlySpan<char> AsSpanSafe(this string? s)  // Returns the string's characters, or an empty span for null.
static ReadOnlySpan<char> TrimWhitespace(ReadOnlySpan<char> s)  // Trims all Unicode whitespace from both ends of characters.
static bool TryParseUInt256HexUtf8(ReadOnlySpan<byte> hexDigits, out ulong u0, out ulong u1, out ulong u2, out ulong u3)  // Parses 0 to 64 UTF-8 hex digits into four limbs; empty is zero; false gives zeros.
static bool TryParseUInt256HexChars(ReadOnlySpan<char> hexDigits, out ulong u0, out ulong u1, out ulong u2, out ulong u3)  // Parses 0 to 64 hex characters into four limbs; empty is zero; false gives zeros.
static bool TryParseUInt256DecimalUtf8(ReadOnlySpan<byte> digitsUtf8, out ulong u0, out ulong u1, out ulong u2, out ulong u3)  // Parses unsigned decimal UTF-8 below 2^256 into four limbs; empty, signs or whitespace fail.
static bool TryParseUInt256DecimalChars(ReadOnlySpan<char> digits, out ulong u0, out ulong u1, out ulong u2, out ulong u3)  // Parses unsigned decimal characters below 2^256 into four limbs; empty, signs or whitespace fail.
static ulong ParseHexUInt64CharsVariable(ReadOnlySpan<char> hexDigits)  // Parses 1 to 16 hex characters; invalid input returns `ulong.MaxValue`, indistinguishable from a valid value.
static bool TryTrimLeadingSign(ReadOnlySpan<char> s, out bool isNegative, out ReadOnlySpan<char> unsignedSpan)  // Strips one leading `+` or `-` from characters; returns false only for empty input.
static bool TryTrimLeadingSignUtf8(ReadOnlySpan<byte> utf8, out bool isNegative, out ReadOnlySpan<byte> unsignedSpan)  // Strips one leading `+` or `-` from UTF-8; returns false only for empty input.
static void NegateTwosComplement256(ulong u0, ulong u1, ulong u2, ulong u3, out ulong r0, out ulong r1, out ulong r2, out ulong r3)  // Computes the 256-bit two's-complement negation of four little-endian-ordered limbs.
static bool IsAllHexChars(ReadOnlySpan<char> chars)  // Returns true if every character is an ASCII hex digit, including for empty input.
static bool TryUnquoteJsonUtf8(ReadOnlySpan<byte> utf8, out ReadOnlySpan<byte> unquoted)  // Strips one surrounding pair of double quotes if present; returns false if the result is empty.
static void WriteHexUInt64CharsFixed16(Span<char> destination16, ulong value, bool uppercase)  // Writes exactly 16 hex characters; throws `ArgumentException` unless the destination length is 16.
static void WriteHexUInt64Utf8Fixed16(Span<byte> destination16, ulong value, ReadOnlySpan<byte> alphabet)  // Writes 16 bytes using `alphabet` (16 entries); destination must be exactly 16 or `ArgumentException`.
static int CountLeadingZeroBytes256BigEndian(ulong u0Msb, ulong u1, ulong u2, ulong u3Lsb)  // Counts leading zero bytes, 0 to 32, of a 256-bit value given most significant limb first.
static bool TryDecodeBase58ToUInt256BigEndian(ReadOnlySpan<byte> base58Utf8, out ulong u0Msb, out ulong u1, out ulong u2, out ulong u3Lsb)  // Decodes canonical 32-byte Base58 (at most 44 bytes) into big-endian-ordered limbs; false gives zeros.
static int EncodeBase58UInt256BigEndianToUtf8(ulong u0Msb, ulong u1, ulong u2, ulong u3Lsb, Span<byte> destination)  // Writes a 256-bit value as Base58 and returns the byte count, or -1 if too small.
static int GetHexDecodedByteCount(int hexDigitCount, bool allowOddLength)  // Returns decoded byte count, or -1 for negative input or a disallowed odd count.
static bool TryDecodeHexChars(ReadOnlySpan<char> hexDigits, Span<byte> destination, out int bytesWritten, bool allowOddLength)  // Decodes unprefixed hex characters; false on invalid input or small buffer, possibly after partial writes.
static bool TryDecodeHexUtf8(ReadOnlySpan<byte> hexDigitsUtf8, Span<byte> destination, out int bytesWritten, bool allowOddLength)  // Decodes unprefixed UTF-8 hex; false on invalid input or small buffer, possibly after partial writes.
static bool TryEncodeHexChars(ReadOnlySpan<byte> sourceBytes, Span<char> destination, bool uppercase)  // Writes two hex characters per byte; false if `destination` is too small.
static bool TryEncodeHexUtf8(ReadOnlySpan<byte> sourceBytes, Span<byte> destination, bool uppercase)  // Writes two UTF-8 hex digits per byte; false if `destination` is too small.
static ReadOnlySpan<byte> UnquoteJsonStringUtf8(ReadOnlySpan<byte> utf8)  // Returns the input without one surrounding pair of double quotes, or unchanged.
static ulong SampleUInt64LittleEndian(ReadOnlySpan<byte> sourceBytes, int startIndex)  // Reads up to 8 bytes from `startIndex` little-endian, zero-padded; out of range gives 0.
static bool TryParseHexByteUtf8Fixed2(ReadOnlySpan<byte> hex2Utf8, out byte value)  // Parses exactly 2 UTF-8 hex digits into a byte; false gives 0.
static bool TryParseHexByteCharsFixed2(ReadOnlySpan<char> hex2, out byte value)  // Parses exactly 2 hex characters into a byte; false gives 0.
static void WriteHexByteCharsFixed2(Span<char> destination2, byte value, bool uppercase)  // Writes 2 hex characters; throws `ArgumentException` unless the destination length is 2.
static void WriteHexByteUtf8Fixed2(Span<byte> destination2, byte value, ReadOnlySpan<byte> alphabet)  // Writes 2 bytes using `alphabet` (16 entries); destination must be exactly 2 or `ArgumentException`.
static bool TryDecodeBase58To64(ReadOnlySpan<byte> base58Utf8, Span<byte> destination64)  // Decodes canonical 64-byte Base58 UTF-8; returns false with zeroed output for invalid input, and throws `ArgumentException` unless `destination64` is exactly 64 bytes.
static bool TryDecodeBase58To64Chars(ReadOnlySpan<char> base58Chars, Span<byte> destination64)  // Decodes canonical 64-byte Base58 characters; returns false with zeroed output for invalid input, and throws `ArgumentException` unless `destination64` is exactly 64 bytes.
static bool TryNormaliseHexTokenUtf8(ReadOnlySpan<byte> utf8Token, out bool isNull, out bool isNegative, out ReadOnlySpan<byte> hexDigitsUtf8)  // Trims whitespace, quotes, sign and `0x`; unquoted `null`, `0x`, `-` succeed; `""` and quoted `null` fail.
static bool TryParseBigIntegerHexUnsignedUtf8(ReadOnlySpan<byte> hexDigitsUtf8, int maxHexDigits, out BigInteger value)  // Parses hex into a non-negative `BigInteger`, empty as zero; over `maxHexDigits` fails; negative maximum throws.
static bool TryWriteHexMinimalUtf8(ReadOnlySpan<byte> unsignedMagnitudeBigEndian, bool write0xPrefix, bool uppercase, Span<byte> destinationUtf8, out int bytesWritten)  // Writes big-endian bytes as hex without leading zeros (zero is `0`); false if too small.
static int GetMaxHexUtf8LengthFromMagnitudeByteCount(int magnitudeByteCount, bool includeSign, bool include0xPrefix)  // Returns worst-case hex length with optional sign and prefix; negative or overflowing counts throw.
```
