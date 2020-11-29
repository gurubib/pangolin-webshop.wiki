## Parsing logic:
### Constants:
The parser uses the following constants as theoretical maximum values for the given fields:
* The maximum size of a CAFF file: **1 GB**
* The maximum length of the creator field: **10.000 Bytes**
* The maximum length of the caption field: **10.000 Bytes**
* The maximum number of animations: **1.000.000**
* The maximum duration of one animation: **1 Min**
* The maximum size of a CIFF header: **10.0000 Bytes**
* The maximum content size of a CIFF file: **30.000.000 Bytes**
* The maximum length of the tags: **10.000 Bytes**

When parsing the value of the fields listed above, buffers are not dynamically allocated on the heap, they are created on the stack with the sizes of the given maximum values.

### Parsing:
The Parser receives the name of a CAFF file as a command line argument. The output of the Parser is an animated file, which is placed in the same directory where the input file is.

Parsing is done step-by-step. In each step, the value of the "next" field is parsed (copied into a variable from the file buffer). Before the copy, the availability of the to-be-copied bytes are checked, therefore it's not possible to over read the file buffer. Upon any kind of error, the parsing is terminated.

1. Before the file is opened, initial checks are performed (existence of the file name as an argument, correctness of the extension, existence of the file).
2. The file is opened and its content is copied into the file buffer.
3. The first few bytes of the file buffer are parsed as a CAFF Header block.
4. The next few bytes are parsed as a Credits or Animation block (there should be exactly one Credits block, and exactly as much Animation blocks as indicated in the Header, the order of these blocks are not checked).
5. Within each block, fields are parsed one by one according to the protocol format.
6. When the expected number of blocks have been parsed, the parsing is successful only if the end of the file has been reached.

## Image generation:
For generating gif files we used Magick++, which is the object-oriented C++ API to the ImageMagick image-processing library. From the parsed blocks we have animation blocks that defines the properties of the needed gif file. Iterating over them we can create a list of frames that allows us to create the gif file.