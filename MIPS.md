This is QEMU with [MIPS DSP ASE patches](http://comments.gmane.org/gmane.comp.emulators.qemu/144270) applied plus [a minor bugfix](https://github.com/ssvb/QEMU/commit/1c4cdfc0e4d06e3e231b480b2e053ac1994dfdde). I'm going to keep this repository up until MIPS DSP ASE is properly supported in the official QEMU repository.

One possible use for it is to run [pixman](http://pixman.org/) test suite to verify the correctness of MIPS DSP ASE pixman optimizations without having access to MIPS hardware. This can be done by using the following steps:

1. Get the sources and compile QEMU itself:
```sh
$ git clone -b mips-dsp-ase git://github.com/ssvb/QEMU.git
$ cd QEMU
$ ./configure --enable-user --static
$ make -j8
```
2. The resulting binaries **mips-linux-user/qemu-mips** (big endian variant) and **mipsel-linux-user/qemu-mipsel** (little endian variant) can be registered via [binfmt_misc](http://en.wikipedia.org/wiki/Binfmt_misc) to handle MIPS binaries transparently (be sure to update "/usr/bin/qemu-mips" and "/usr/bin/qemu-mipsel" substrings with the full paths to the binaries):
```sh
# echo ':mips:M::\x7fELF\x01\x02\x01\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x02\x00\x08:\xff\xff\xff\xff\xff\xff\xff\x00\xfe\xff\xff\xff\xff\xff\xff\xff\xff\xfe\xff\xff:/usr/bin/qemu-mips:' > /proc/sys/fs/binfmt_misc/register
# echo ':mipsel:M::\x7fELF\x01\x01\x01\x00\x00\x00\x00\x00\x00\x00\x00\x00\x02\x00\x08\x00:\xff\xff\xff\xff\xff\xff\xff\x00\xff\xff\xff\xff\xff\xff\xff\xff\xfe\xff\xff\xff:/usr/bin/qemu-mipsel:' > /proc/sys/fs/binfmt_misc/register
```
3. Get a MIPS cross-compiler (preferably both big and little endian). At least in [Gentoo Linux](http://www.gentoo.org/) it is [very easy thanks to crossdev](http://www.gentoo.org/proj/en/base/embedded/handbook/?part=1&chap=2):
```sh
# emerge crossdev
# crossdev -t mips-unknown-linux-gnu -v -b --b 2.20.1-r1 --g 4.4.7 --k 3.1 --l 2.10.1-r1 --without-headers
# crossdev -t mipsel-unknown-linux-gnu -v -b --b 2.20.1-r1 --g 4.4.7 --k 3.1 --l 2.10.1-r1 --without-headers
```
It may or may not be more difficult in the other distros. As the last resort one could even try [pre-built MIPS cross-toolchain binaries from CodeSourcery](https://sourcery.mentor.com/GNUToolchain/subscription3130?lite=MIPS).

4. Fetch the latest pixman sources and run its test suite:
```sh
$ git clone git://anongit.freedesktop.org/pixman
$ cd pixman
$ ./autogen.sh
$ export CFLAGS="-O2 -march=mips32r2 -mdspr2"
$ ./configure --host=mipsel-unknown-linux-gnu --enable-static-testprogs --disable-libpng --disable-openmp
$ make -j8
$ time make check
```
If everything works correctly, you should get something like this:
```
PASS: a1-trap-test
PASS: pdf-op-test
PASS: region-test
PASS: region-translate-test
PASS: fetch-test
PASS: oob-test
PASS: trap-crasher
PASS: alpha-loop
PASS: scaling-crash-test
PASS: scaling-helpers-test
PASS: gradient-crash-test
region_contains test passed (checksum=D2BF8C73)
PASS: region-contains-test
PASS: alphamap
PASS: stress-test
composite traps test passed (checksum=E3112106)
PASS: composite-traps-test
blitters test passed (checksum=A364B5BF)
PASS: blitters-test
glyph test passed (checksum=1B7696A2)
PASS: glyph-test
scaling test passed (checksum=2818D5FB)
PASS: scaling-test
affine test passed (checksum=74050F50)
PASS: affine-test
PASS: composite
===================
All 20 tests passed
===================

real	32m0.208s
user	31m19.000s
sys	0m3.980s
```
To be sure that the MIPS DSP ASE code actually gets run through emulation, it is possible to artificially introduce bugs in [pixman-mips-dspr2-asm.S](http://cgit.freedesktop.org/pixman/tree/pixman/pixman-mips-dspr2-asm.S?id=pixman-0.26.2) and check if this gets caught by the test suite.