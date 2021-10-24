# Qucik start
This is a guide writen to the new user or everyday running of Magphi.

## Installation
### Conda installation
``` # Comming soon ```

### Pip install
Make sure you have the right versions of Samtools and Bedtools installed

``` # Comming soon ```

### OTHERS?


## Constructing seed seqeunce file
Seeq sequences are what define a region in which the user is interested. These seqeunces can be core genes, or known stretches of DNA that surround a specific region. It is recommended that seed seqeunces are no less than 100 bp, as BLAST does not work well for smaller pieces of DNA.

### Rules to follow for seed sequnces
* Seed seqeunces should be no less than 100 bp
* Names should be unique for each pair of seed sequnces
* Each name of a seed seqeunce in a pair should be appended with either ```_1``` or ```_2``` to make them unique within the pair.
* If a seed seqeunces is used twice it should be given duplicated in the fasta file and given two unique names

### Examlpe seed seqeunce file:
```
>phageA_1
CTGGTCGGTTGGTATATAGTGTTCGCACTG.....
>phageA_2
CACTTGTAACACAACCAGACCCCCCCGGAA.....
>spec_phage1
CACTTGTAACACAACCAGACCCCCCCGGAA.....
>spec_phage2
TGCAGTTCCCCATGGGGTGTAGGTGTAACG.....
```

## Genomes
Genomes should be in either Fasta format or GFF3 format with the genome appended in the end of the file, with the ##FASTA line seperating the annotation from the appended fasta genome.
Only a single file format (either Fasta or GFF) is allowed in a single run. Files can be Gzipped, but a mix of Gzipped and non-Gzipped files are not allowed.

### Rules to follow for input genomes
* Fasta of GFF3 format with appended genome
* Only Fasta of GFF files for a single run, no mixing
* Genomes can be Gzipped, but only Gzipped or not for a single run.

## Results
For each seed seqeunce pair given as input a subfolder in the output folder will be created. In a seed seqeunce subfolder extracted genetic seqeunces and annotations can be found.

Additional outputs are tables summarising findings from the Magphi run. Besides ```Primer_pairing.tsv``` the output tables all contain the name of genomes given as the first column or as the row values. The column values are the seed sequences identified for the run.

### Summary tables
* ```Primer_pairing.tsv``` - Gives the common name identified for a seed seqeunce pair and the two seed seqeunces found in the pair. Can be used to check if Magphi identified seed seqeunce pairs as intended by the user
* ```contig_hit_matrix.csv``` - Indicates the number of locations a pair of seed seqeunces were identifed to map in a given genome by BLAST. Can be used to evaluate primer specificity.
* ```inter_primer_distance.csv ``` - Distance between merged seed seqeunces in a pair. Additional columns will be added for each seed seqeunce that is found to be next to a seqeunce break. - Can be used to evaluate insertions of genetic material between seed seqeuences
* ```annotation_num_matrix.csv``` - The number of annotated features extracted from a GFF file, if any can be found between merged seed seqeunces. This can be used to evaluate changes in gene/genetic feature content.
* ```master_primer_evidence.csv``` - Overview of how each seed seqeunce pair was found to map, merge, and extract for a specific genome. This is easily the most usefull output for evaluating seed seqeunce quality, and large scale impression of output quality.

### Outputs to expect
Extracted fasta seqeunces should be exprected for all evidence levels of 6 and above. Outputs containing annotations can only be given for GFF input files and is expected for evidence level = 9, but can also be found for evidence level = 6. Outputs 0 to 5 and 7 will have no outputs

### Evidence level overview
0. No primers hit
1. One primer hit
2. Multiple primer hits - W. no solution – no overlaps
3. Multiple primers hits – W. no solution – multiple overlaps
4. Multiple contig end reached by primers
5. Multiple primer hits – W. resolution to narrow to two
6. Two primers hit on separate contigs
7. Only two primers hit, on same contig – not merged
8. Two primers merged
9. Two primers merged w. annotations between

## Improvements
Depending on the evidence level some changes can be made to imporive a Magphi run. Below are some points to consider:
* Too large a maximum distance may result in draft genomes having an evidence level of 3 or 4, however decreasing the max distance may result in false region being extracted
* Dividing seed sequence pairs with similar max distance into seperate runs is a good trick to maximise likelihood of good extractions.
* MORE # TODO 

## Post processing
depending on the analsyis multiple post processing steps can be conducted.
The ```.csv``` files produced by Magphi can be loaded into Phandango [ref**] and illustrated against a phylogeny for quick and easy visual inspection.
GFF output files can along with their matching fasta file be used as input into Clinker [ref**] for visual inspection of gene annotations. CD-hit can also be used to cluster output fasta files to identify regions with similar nucleotide identity and length using ```cd-hit-est```. The above points are just examples and many other methods can be used depending on your research question.