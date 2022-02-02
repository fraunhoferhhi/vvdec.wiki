This sections shows all the changelog which includes records of major changes, new features and bug fixes.  
All White papers can also be found for each version.

# v1.3
* Improved tune-in behavior
* 3x memory reduction
* MinGW support
* Cleanups
* Minor SIMD improvements
* WASM improvements (support for 32-bit browsers and theoretically UHD decoding) 

# v1.2
* White paper: [VVdeC v1.2](https://github.com/fraunhoferhhi/vvdec/wiki/data/vvdec-v1.2.0-v1.pdf)
* Added WebAssembly build option
* Added and improved some SSE41 SIMD
* Minor improvements to ALF, DMVR and LMCS processing
* Library: added option to remove padding from YUV on output
* Bugfixes

# v1.1.2
* Bugfixes (including conformance and memory leaks)

# v1.1.1
* Cleanup of data structures
* Bugfixes (including conformance)

# v1.1.0
* Sample application allows decoding to standard output
* Checking the actual output YUV MD5 sum in the test-suite, ensuring picture order is correct
* Bugfixes (including conformance)

# v1.0
* White paper: [VVdeC v1.0](https://github.com/fraunhoferhhi/vvdec/wiki/data/vvdec-v1.0.0-v1.pdf)
* Support for sub-pictures, GDR, mixed slice types within a frame
* Lib-interface changed to pure C
* Support for all Main10 conformance bitstreams from [9]
* Improved handling of internal errors
* Encapsulated all internal classes in a namespace
* Minor cleanups and bugfixes

# v0.2
* White paper: [VVdeC v0.2](https://github.com/fraunhoferhhi/vvdec/wiki/data/vvdec-v0.2-r1.pdf)
* Changed license to modified 3-clause BSD
* Memory reductions by removing obsolete look-up-tables
* Fixed syntax for multiple slices
* Fixed syntax for Decoded Picture Hash SEI
* Fixed and extended the conformance test set

# v0.1.2
* Various bugfixes
* Fixed handling of multiple slices
* Fixed handling of multiple tiles
* Cleanup of CABACReader and VLCReader to align with spec [1]
* Extended the set of tested conformance sequences
* Changed semantics of --threads and --parsedelay parameters

# v0.1.0
* Initial release