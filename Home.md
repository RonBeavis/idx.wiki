![idX project logo](https://github.com/RonBeavis/idx/blob/master/wrapper/idx.png)
### Introduction

idX is project to try to develop a relatively simple search engine to identify peptides based on MS/MS signals, based on lessons learned from developing the first generation of kernel-based algorithms, σε.π. The project is written in Python 3, with the intent of keeping the code straightforward enough to be used for both research and tutorial purposes.

The following packages must be installed in Python 3:

    ujson; and
    scipy.

To test the algorithms, use <a href="http://thegpm.org/idx" target="_blank">the demo site</a>, hosted by the GPM. You will need an MGF format file of data from a proteomics experiment using a mass spectrometer that has parent ion mass resolution ≤ 20 ppm.

## Oddities.

idX uses neutral monoisotopic molecular masses rounded to the nearest millidalton for all calculations and for specifying modifications. Therefore, the mass associated with iodoacetamide derivatization of a cysteine residue —57.021464 Da— is specified as 57021 mDa.

idX uses kernel files rather than FASTA files to obtain peptide sequences. A kernel file has some features of an index and a spectrum library but its main purpose is to simplify the task of calculating fragment ion masses and adapting them to the modifications specified for a particular analysis. It also allows for additional information to be passed to the identification at run time about special processing that may be desirable for a particular peptide sequence.

idX uses only one core of your CPU to carry out PSM assignments. This means that you can run multiple copies of idX simultaneously, so long as your computer has enough memory.

idX was designed for use with data obtained from instruments that can measure parent and fragment ion masses with high accuracy. It can be used to analyze data from other types of instruments, but the design and testing aimed at producing the best results for high accuracy measurements. Use with inherently low accuracy instruments (_e.g._, LTQ, LCQ) would not be appropriate.