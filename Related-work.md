Is this sort of project original?  No, there are a lot of other alternatives in both binary analysis and decompiling.  Here are some of them along with some other projects in related areas that I might try to interface to in various ways.

# General purpose (libraries, multiple tools, etc)

* ERESI (free, open source, http://www.eresi-project.org/): mature toolsuite with lots of features
* IDA Pro (commercial, closed source, http://www.hex-rays.com/idapro/): heavy duty disassembling and decompiing on several architectures
the bastard disassembler (free, open source, http://bastard.sourceforge.net/): libraries and command line disassembly environment, modular
* Binary Analysis Platform (BAP) (http://bap.ece.cmu.edu/): think this is mostly an API to build tools off of
* Metasm (free, open source, http://metasm.cr0.org/): probably the best open source disassembly toolkit and even had a fledgling decompiler now.  Has a functional, but limited GUI.

# Decompilers

* IDC (http://idc.sourceforge.net/wiki/): x86 decompiler
Boomerange (free, open source, http://boomerang.sourceforge.net/): retargettable open source decompiler.  I didn't know about this one when I started and otherwise would have seriously considered joining it.  If nothing else, I should be able to learn a lot from their code which seems to have similar goals
* relipmoC (http://sourceforge.net/projects/relipmoc/): GCC C decompiler
* Hex-Rays (commercial, closed source): goes with IDA, undoubtably the most powerful decompiler I know of save for the fact REC might support more architectures.  It is important as it sets the leader for quality standards.
* REC (free, closed source, http://www.backerstreet.com/rec/rec.htm): multi-architecture decompiler.  Probably the best free decompiler out there.
* .NET reflector (free?, closed source, http://www.red-gate.com/products/reflector/): decompiles .NET files
* Desquirr (free, open source, but commercial dependency, http://desquirr.sourceforge.net/desquirr/): IDA based decompiler.  Was a thesis and not actively maintained
* Andromeda (commercial, closed source, http://shulgaaa.at.tut.by/): looks to be an old/outdated piece of junk, but hey you never know
* Anatomizer (uh dunno its in japanese, http://jdi.at.infoseek.co.jp/): look into this one
* dcc (http://www.itee.uq.edu.au/~cristina/dcc.html): was someone's thesis, probably no longer maintained


# Debuggers

* OllyDbg (free, closed source): Windows debugging
* PyDbg (free, open source): Python based (Windows?) debugging.  PyMei provides a sweet GUI for it
* Immunity debugger (free, closed source): Python based debugger with OllyDbg like GUI which is cool since Python >>> OllyScript
* GDB (free, open source): primary debugger for developers on many UNIX systems.  I'd like to be able to implement and interface to its debug protocols.

# Assembly

* GNU binutils (free, open source, http://www.gnu.org/software/binutils/): free world assembly backbone.  I use and will continue to increase support for this library 
* computer_intelligence_assembler_disassembler (free, open source, http://home.hccnet.nl/a.w.m.van.der.horst/forthassembler.html): some reason I tagged this before as having interesting disassembly properties, will have to look into again

# Compilers

* LLVM/clang (http://clang.llvm.org/): flexible compiler framework
* SUIF (http://suif.stanford.edu/):

# Dynamic analysis

* valgrind (free, open source, http://valgrind.org/): impressive dynamic analysis error checking
* KLEE

# Misc

* s-record (free, open source, http://srecord.sourceforge.net/): supports a number of obscure embedded object formats
* QEMU (free, open source, http://wiki.qemu.org/Main_Page): generic machine representation.  In particular, it defines peripherals which could be very important for embedded decompilation

# References

1. Various things I come acrosss...
2. http://strategoxt.org/Transform/DeCompilation

