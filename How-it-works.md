# How it works

Magphi will try to extract regions of interest given a set of genomes either with or without annotation (Fasta of GFF format), and a set of seed sequences in a multi sequence fasta format. Magphi is Based loosely on the principle of tools like seqkit but for larger and less specific priming regions and is able to work on GFF files.

1. First step is pairing seed sequences that are given as input to identify pairs that should be used to define regions of interest.

2. Next step for Magphi is to use BLAST[ref] to identify the locations of the seed seqeunce pairs within a given genome. subseqeuntly bedtools is used to try and
merge locations of seed seqeunces based on a set maximum distance provided by the user (default 50 kb). If merger of seed seqeunce locations is possible, this new region will be used to extract the resulting sequence and possibly annotation file.

3. Resulting files will be divided between folders in the output directory, with one folder per input seed seqeunce pair.
Other outputs include tables summarising number of genomic locations found for a seed seqeunce pair, size of extracted genomics sequences, number of annotations extracted, how seed sequences were paired, and evidence levels ([INSERT REFERENCE***])

## Handling contig breaks
In the event of a contig break Magphi will attempt to extract up to the maximum distance provided by the user from each
primer until it hits a contig break. If successful and only hitting one break per seed sequence in a pair it will output a file with the primer name and break. These files can be useful but should always be inspected to determine if the correct hit has been obtained.

primer_1_break.fasta
primer_2_break.fasta

## Merging seed sequences into pairs
Names of seed seqeunces are used to merege these into pairs. This process is done iteratively by searching for the longest common name between seed sequnces not already found to pair. If a unique mate to a given seed seqeunce can not be identified in the remaning set of seed sequence names, then it is returned to the remining set of seed seqeunce names and the next is searched for. This process can be done up to 1000 times before the process of combining seed seequnces is stopped.

The best best way of naming primers is to choose a name and then appending ```_1``` and ```_2``` for each of the two seed sequences. This should result in a pool of unique seed seqeunces that should not collide and cause problems during the pairing process. It is however a good idea to quickly check the ```primer_pairing.tsv``` following runs with multiple primers not used previously.
