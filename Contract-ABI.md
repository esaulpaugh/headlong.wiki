## Contract ABI Codec

### Description

Canonicalizes and parses function signatures, encodes and decodes contract ABI calls. Offers detailed error messages for illegal signature syntax and non-matching arguments. Supports up to 255-dimensional arrays (same as Java) and arbitrarily nested tuples (tested to depth of 2000).

Before encoding, the output length is calculated so that a buffer of the correct length can be allocated. Encoding is done strictly left-to-right (no backtracking to insert offsets).

During decode, dynamic element offsets are read but their values are not necessary to complete the process as decoding is done strictly left-to-right.

### Usage

    Function f = new Function("f(uint,uint32[],bytes10,bytes)");
    Tuple args = new Tuple(BigInteger.valueOf(0x123), new int[] { 0x456, 0x789 }, "1234567890".getBytes(UTF_8), "Hello, world!".getBytes(UTF_8));
    ByteBuffer buffer = f.encodeCall(args);
    printABI(buffer.array());
    Tuple decoded = f.decodeCall(buffer.array());
    Assert.assertEquals(args, decoded);

### Tests

MonteCarloTest generates a random function signature, parses it, generates random matching arguments, encodes and decodes a function call, and tests for equality. Done N number of times successively. Randomness is based on an inital seed, and is fully replayable. Customizable parameters for maximum tuple/array depth/length are used to constrain memory usage and running time.