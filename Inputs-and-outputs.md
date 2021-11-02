# File to describe input and output parameters more indepth

# Inputs
## Genomes
Genome(s) of interest in which seed seqeunces should be used to extract or examine a genomic reigon. These can be in fasta format or GFF with an appended genome. Input genomes can be Gzipped, but Gzipped and non-Gzipped input files can not be mixed.  
### Examples of input genomes:  
### Fasta:
```
>Sample_genome_1
TCAGTACGCTAGAAGTACGTCTGATGCATGTAGATCGACTGATGTGTC
```
### GFF with appended genome:
```
##gff-verion 3
Sample_genome_1 gene 5   15  .  +   0   locus_tag='gene_00001'
##FASTA
>Sample_genome_1
TCAGTACGCTAGAAGTACGTCTGATGCATGTAGATCGACTGATGTGTC
```

## Seed seqeunces
Seed seqeunces should be stretched of nucleotides (A, T, C or G) given in a multi fasta file. Each fasta entery should have a unique name, but should allow Magphi to identify inteded mate seqeunces for pairs. The easiest way to ensure this is to name each seed sequence pair and append the individuals in the pair with either ```_1``` or ```_2```. Magphi will check if the given number of seed seqeunces is an equal number, meaning each seed seqeunce have a mate to form a pair with. This dictates that a seqeunce used in multiple seed seqeunce pairs has to be be dubplicated and named appropriatly (i.e. ```>phageA_2``` and ```>spec_phage1``` in example below). Magphi will exit with an error if seed sequnece pairing is unsuccesful and guide you to problematic names.  
Example:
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

## Max distance
`-md` is used to indicate the distance allowed between the individual seed sequences in a pair or the seed sequence and the end of a contig. It is good to have a rough idea of the maximum distance expected, as a too large maximum distance often result in poor extraction of the intended region, due to seed seqeunces' abitity to reach both ends of a contig in draft genomes.  
When working with draft genomes, decreasing the maximum distance to improve evidence levels should be done with caution, as this is can extract regions other than the intended. It is therfor better to stay cautious and use a max distance not too small nor too large.

## Include primers
```-ip``` can be used to include the seqeunce to which seed sequences aligned. This is usefull for some types of analysis, as it allows the researcher to have a common reference point across extractions. 

## Output altering flags
Mapghi will by default only output fasta and Gff files for complete stretches of sequence and annotations. This means that seed seqeunces connectiong to contig breaks will not result in any fasta of Gff file outputs.
* -b can be used to output fasta and Gff files for seed seqeunces connecting to contig breaks.  
* -n Can be used to avoid any fasta of Gff files being outputted from any type of evidence level. This can be used for structural analysis where placement or content between seed sequences is important, or for screening of large datasets where output files take up too much memory.

# Outputs

## ```Primer_pairing.tsv```  
Gives the common name identified for a seed seqeunce pair and the two seed seqeunces found beloning to the pair. Can be used to check if Magphi identified seed seqeunce pairs as intended by the user.

## ```contig_hit_matrix.csv```
Indicates the number of locations a pair of seed seqeunces were identifed to map in a given genome by BLAST. Can be used to evaluate primer specificity.

## ```inter_primer_distance.csv ```
Distance between merged seed seqeunces in a pair. Additional columns will be added for each seed seqeunce that is found to be next to the end of a contig. 
This output Can be used to evaluate insertions of genetic material between seed seqeuences. It can further be used to determine if primers have changed position in the genome, especially in complete genomes with a large maximum distance allowed.

## ```annotation_num_matrix.csv```
The number of annotated features extracted from a GFF file, if any can be found between merged seed seqeunces. This can be used to evaluate changes in gene/genetic feature content. ```nan``` will be inserted if there is no region found for a GFF file.

## Evidence levels
```master_primer_evidence.csv``` - Overview of how each seed seqeunce pair was found to map, merge, and extract for a specific genome. This is easily the most usefull output for evaluating seed seqeunce quality, and large scale impression of output quality.

0. One or no seed seqeunce hit the genome
1. Multiple seed seqeunces hit with no overlap
2. 'Multiple 'seed seqeunces hit with multiple connections
3. Seed(s) deleted due to overlap or placed at end of contig and seeds are excluded
4. 
   A. Two Seed sequences hit on seperate contigs - No connection

   B. Two Seed sequences hit on seperate contigs - with connection no annotations

   C.Two Seed sequences hit on seperate contigs - with connection and annotations
5. 
   A. Two seed seqeunces hit on same contig - not connected

   B. Two seed seqeunces hit on same contig - connected no annotations
   
   C. Two seed seqeunces hit on same contig - connected with annotations

### Expected fasta and Gff outputs:  
```-n``` will result in no outputs  
0-3 no outputs  
4 and 5:  
A. No outputs  
B. Fasta outputs (```-b``` for 4B)  
C. Fasta and annotation outputs (```-b``` for 4C)


## Previous evidence levels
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
