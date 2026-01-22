## Game directory structure
## Compression
The game files use ZLIB compression (with a custom magic header), with only a few file types which are found uncompressed (some of the shader files, for example). Only the data section of the files are compressed (in other words, the header section, which corresponds to the first 0x80 bytes, are always uncompressed).
