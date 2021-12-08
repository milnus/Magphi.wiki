# How it works

Magphi will try to extract regions of interest given a set of genomes either with or without annotation (Fasta of GFF3 format), and a set of seed sequences in a multi sequence fasta format. Magphi is Based loosely on the principle of tools like seqkit but for larger and less specific priming regions and is able to work on GFF files.

1. First step is pairing seed sequences given as input to identify pairs that should be used to define regions of interest.

2. Next step for Magphi is to use [BLAST](doi.org/10.1016/S0022-2836(05)80360-2) to identify the locations of the seed seqeunce pairs within a given genome(s). subseqeuntly bedtools is used to try and
merge locations of seed seqeunces based on a set maximum distance provided by the user (default 50 kb). If merger of seed seqeunce locations is possible, this new region will be used to extract the resulting sequence and possibly annotation file.

3. Resulting fasta and GFF files will be divided between folders in the output directory, with one folder per input seed seqeunce pair.
Other outputs include tables summarising number of genomic locations found for a seed seqeunce pair, distance between connected seed seqeunces, number of annotations between connected seed sequences, how seed sequences were paired, and [evidence levels](https://github.com/milnus/Magphi/wiki/Inputs-and-outputs#evidence-levels).

## Handling contig breaks
In the event of seed seqeunces being placed on seperate contigs, Magphi will attempt to 'connect' seed seqeunces by allowing connections between seed sequenes and a contig break, with a max distance equal to the max distance given by the user (default: 50). If connections can be successfully identified, with only one contig break to seed sequence connection per seed seqeunce output file(s) can be obtained using ```-b```, and their evidence level will be increased. Output files given using ```-b``` can be useful but should always be inspected or analysed with a critical mind to determine if the correct hit has been obtained.

Seed sequences next to a contig break are named like the following:  
```genome-seed_sequnce_1_break.fasta```  
```genome-seed_seqeunce_2_break.fasta```

## Merging seed sequences into pairs
Names of seed seqeunces are used to merege these into pairs. This process is done iteratively by searching for the longest common name between seed sequnces not already found to pair. If a unique mate to a given seed seqeunce can not be identified in the remaning set of seed sequence names, then it is returned to the remining set of seed seqeunce names and the next is searched for. This process can be done up to 1000 times before the process of combining seed seequnces is stopped.

The best best way of naming seeds is to choose a name and then appending ```_1``` and ```_2``` for each of the two seed sequences. This should result in a pool of unique seed seqeunces that should not collide and cause problems during the pairing process. It is however a good idea to quickly check the ```seed_pairing.tsv``` following runs with multiple seeds not used previously.

## How input genomes are recognised
### Fasta files  
Fasta files are recognised by having a ```>``` followed by at least one additional character in the first line. Files are also checked for empty lines in the middle of the fasta file, as this is not allowed in fasta files.   

### GFF files
This format is checked for the presence of ```##gff-version 3``` as the first line and ```##FASTA``` to seperate lines of annotations from the genome.

Disagree with how files are recognised? Have I violated or overlooked a format feature of use? Please let me know, I am happy to learn!

## Using complete genomes
As Fasta and GFF formats do not have a robust way of indicating whether a genome is circularised or not, Magphi handles all genomes or stretches of genomes as being linear. This may cause issues when dealing with things around the origin of replication.

## Rough guide on speed
Here is a very rough guide on how low Mapghi takes to complete a search.  

349 genomes in Gff format, 1 seed set completed in:  
 ```~ 2 min 50 sec with 8 cpus```  
 ```~ 2 min 20 sec with 10 cpus```  
 ```~ 2 min 0 sec with 12 cpus```