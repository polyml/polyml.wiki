****Compact 32-bit****

The compact 32-bit version of Poly/ML is available on 64-bit platforms.  It is enabled using the `--enable-compact32bit`  option to the `configure` script which causes the run-time system to be compiled with the appropriate settings and for the bootstrap to build using the 32-bit pre-built compiler.

In this version the fundamental [value](Value) in Poly/ML is a 32-bit quantity.

The rationale for the compact 32-bit version is that generally the performance of a Poly/ML program is limited more by the bandwidth between the processor and the memory than by the speed of the processor.  This is especially true with Isabelle where computations are effectively parallelised but each thread is allocating memory.  Almost always the values are words; frequently the addresses of other cells.  Using 32-bit quantities rather than 64-bit quantities allows more effective use of the channel between processor and memory.

Using 32-bit quantities rather than 64-bit quantities comes at the cost of more complexity in the run-time system especially the garbage-collector and it also limits the size of the heap that can be addressed.  However this is not as severe as would appear at first sight.

As on all platforms values with the bottom bit set are always numerical and are ignored by the garbage-collector.  Values with the bottom bit clear are addresses and are in effect indexes into the heap which is treated as a single vector of 32-bit words.  Since these values are always even every cell must be aligned on an even word boundary.  Normally cells in the heap are contiguous and several parts of the run-time system rely on that but in the compact 32-bit version cells that would occupy an odd number of words are followed by an unused filler word.

As far as possible the same code is used for all versions.  The `POLYML32IN64`  define is set if the run-time system is being compiled for the compact 32-bit version.
