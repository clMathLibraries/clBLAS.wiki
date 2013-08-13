## KPRINTF template renderer

Most of the L2 routines and all of the L1 routines are not dynamically generated, but are written in a static style that allows the datatypes to be generic.  This is an attempt to combine the ease of use of having a kernel .cl file, but being able to specialize the algorithm for the different datatypes that that BLAS supports.

The documents below captures the rational, design and algorithms used to develop the kernels for the kprintf tempalte renderer

### L3 & L2 routines
* [TRMV, TRSV, SYMM](Kprintf.doc/TRMV.TRSV.SYMM.docx)
* [HEMV, GER, GERU, GERC, HER, HER2, SYR, SYR2, HEMM, HERK](Kprintf.doc/HEMV.GER.HER.SYR.HEMM.HERK.docx)
* [GBMV, TBMV, SBMV, HBMV, TBSV]( Kprintf.doc/GBMV.TBMV.SBMV.HBMV.TBSV.docx )
* [HPMV, SPMV, TPMV, TPSV, HPR, SPR]( Kprintf.doc/HPMV.SPMV.TPMV.TPSV.HPR.SPR.docx )
* [HER2K](Kprintf.doc/HER2K.docx )

### L1 routines
* [SWAP, SCAL, SCAL, COPY, AXPY, DOT](Kprintf.doc/SWAP.SCAL.SCAL.COPY.AXPY.DOT.docx)
* [ROT, ROTM, ROTG, ROTMG](Kprintf.doc/ROT.ROTM.ROTG.ROTMG.docx)
* [ASUM, DOTU, DOTC, AMAX, NRM2](Kprintf.doc/ASUM.DOTU.DOTC.AMAX.NRM2.docx)
