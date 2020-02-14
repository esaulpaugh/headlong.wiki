## Contract ABI Codec

### Description

Canonicalizes and parses function signatures, encodes and decodes contract ABI calls. Offers detailed error messages for illegal signature syntax and non-matching arguments.

Supports Java types of `Integer`, `int[]`, `Long`, `long[]`, `BigInteger`, `BigDecimal`, `Boolean`, `boolean[]`, `String`, `byte[]`, a custom `Tuple` type, and arrays of any of these. Arrays can have up to 255 dimensions (max allowed by the JVM) and tuples can be arbitrarily nested (tested to depth of 2000). Can handle roughly 225,000 function call encodes or decodes per second, single-threaded on a laptop.

### Usage

```java
Function f = new Function("baz(uint32,bool)"); // canonicalizes and parses any signature automatically
Tuple args = new Tuple(69L, true);

// Two equivalent styles:
ByteBuffer one = f.encodeCall(args);
ByteBuffer two = f.encodeCallWithArgs(69L, true);

System.out.println(Function.formatCall(one.array())); // a multi-line hex representation

Tuple decoded = f.decodeCall((ByteBuffer) two.flip());

System.out.println(decoded.equals(args));
```

```java
TupleType tupleType = TupleType.parse("(int8,bytes1,uint16,string)");

Tuple values = new Tuple(-1, new byte[] { 0x42 }, 0x2424, "Hello, world!");

tupleType.validate(values);

byte[] packed = tupleType.encodePacked(values);
```

### Tests

MonteCarloTest is basically a fuzzer that generates a random function signature, parses it, generates random *matching* arguments (no invalid data), encodes and decodes a function call, and tests for equality. Done N times successively. Randomness is derived from an inital seed, and is fully replayable. Customizable parameters for maximum tuple/array depth/length are used to constrain memory usage and running time.

### Implementation Details

Decoding operates in STRICT MODE by default (may be made lenient by modifying commented code in TupleType.decodeTails and ArrayType.decodeObjectArrayTails. See also https://github.com/ethereum/solidity/commit/3d1ca07e9b4b42355aa9be5db5c00048607986d1).

Before encoding, the output length is calculated so that a buffer of the correct length can be allocated. Encoding is done strictly left-to-right (no backtracking to insert offsets).

During decode, dynamic element offsets are read but their values are not used (though they must be greater than zero) as decoding is done strictly left-to-right without allowing gaps.

A limited number of reflective calls are used to support the decoding of multidimensional arrays whose types are known only at runtime.

### Build

Refer to https://github.com/esaulpaugh/headlong/wiki/Build

### Miscellaneous

See also the example app https://github.com/esaulpaugh/headlong-android