## Contract ABI Codec

### Description

Canonicalizes and parses function signatures, encodes and decodes contract ABI calls. Offers detailed error messages for illegal signature syntax and non-matching arguments. Supports up to 255-dimensional arrays (same as Java) and arbitrarily nested tuples (tested to depth of 2000).

### Usage

    Function f = new Function("baz(uint32,bool)");
    ByteBuffer buffer = f.encodeCall(69L, true);
        
    System.out.println("0x" + Function.hex(buffer.array()));
    System.out.println("formatted:\n" + Function.format(buffer.array()));
        
    Tuple decoded = f.decodeCall((ByteBuffer) buffer.flip());
    System.out.println(decoded.equals(new Tuple(69L, true)));

### Tests

MonteCarloTest generates a random function signature, parses it, generates random matching arguments, encodes and decodes a function call, and tests for equality. Done N times successively. Randomness is derived from an inital seed, and is fully replayable. Customizable parameters for maximum tuple/array depth/length are used to constrain memory usage and running time.

### More Details

Before encoding, the output length is calculated so that a buffer of the correct length can be allocated. Encoding is done strictly left-to-right (no backtracking to insert offsets).

During decode, dynamic element offsets are read but their values are not necessary to complete the process as decoding is done strictly left-to-right.

A limited number of reflective calls are used to support the decoding of multidimensional arrays whose types are known only at runtime.