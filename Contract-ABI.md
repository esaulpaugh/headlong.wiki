## Contract ABI Codec

### Description

Canonicalizes and parses function signatures, encodes and decodes contract ABI calls. Offers detailed error messages for illegal signature syntax and non-matching arguments. Supports Java base types of `Integer`, `Long`, `BigInteger`, `BigDecimal`, `Boolean`, `byte[]`, `String`, and a custom `Tuple` type. Supports up to 255-dimensional arrays (same as Java) and arbitrarily nested tuples (tested to depth of 2000). Can handle roughly 250,000 call encodes or decodes per second single-threaded on a laptop.

### Usage

    Function f = new Function("baz(uint32,bool)");
    ByteBuffer one = f.encodeCall(69L, true);
    ByteBuffer two = f.encodeCall(new Tuple(69L, true));
    System.out.println(Function.hex(one.array()));
    System.out.println(Function.format(two.array()));

    Tuple decoded = f.decodeCall((ByteBuffer) one.flip());
    System.out.println(decoded.equals(new Tuple(69L, true)));

### Tests

MonteCarloTest generates a random function signature, parses it, generates random matching arguments, encodes and decodes a function call, and tests for equality. Done N times successively. Randomness is derived from an inital seed, and is fully replayable. Customizable parameters for maximum tuple/array depth/length are used to constrain memory usage and running time.

### More Details

Before encoding, the output length is calculated so that a buffer of the correct length can be allocated. Encoding is done strictly left-to-right (no backtracking to insert offsets).

During decode, dynamic element offsets are read but their values are not necessary to complete the process as decoding is done strictly left-to-right.

A limited number of reflective calls are used to support the decoding of multidimensional arrays whose types are known only at runtime.

### Build

    implementation group: 'com.esaulpaugh',
            name: 'headlong',
            version: '1.0-SNAPSHOT'

Relies on `com.madgag.spongycastle:core:1.58.0.0` for hex encoding