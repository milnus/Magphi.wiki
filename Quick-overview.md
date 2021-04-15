## Magphi wiki


### When to use

if you have moderately large (100bp+) sequences such as genes that you know flank a particular region of your genome
such as phage attachment sites and wish to extract the region in one or more genomes. Particularly useful if there is
some level of acceptable variation in the site that will allow a hit with blast but not a direct pattern match.

If you have small (<100 bp) motifs with confidence as to the number of ambiguities and direction of primer this tool
may not be ideal due to the inability for BLAST to deal with short sequences. consider trying seqkit instead.


### How it works

based loosely on the principle of tools like seqkit but for larger and less specific priming regions Magphi works by 
first using blast to identify the locations of the primer pairs within your genome. It then uses bedtools to try and
merge the hits based on a set distance provided by the user (default 50 kb). If it is able to merge the hits it will
extract the resulting sequence file to a folder named after the primer pair. It also generates summary tables so you 
can quickly tell if your pairs are hitting exactly once each, the size of the extracted sequence and if contig breaks
are preventing extraction.

In the event of a contig break Magphi will attempt to extract up to the maximum distance provided by the user from each
primer until it hits a contig break. If successful and only hitting one break it will output a file with the primer name
and break. These files can be useful but should always be inspected to determine if the correct hit has been obtained.
primer_1_break.fasta
primer_2_break.fasta



### Dependencies

python3 (tested with 3.8.8 and 3.6.13)

bedtools (tested with 2.29.2 and 2.30.0)

biopython (tested with 1.78)

pybedtools (tested with 0.8.2)

samtools (>v1.9)

blast+ (tested with 2.9.0)

Other than Python3 itself, the dependencies can be checked using the check_dependencies.py script by calling
```
python3 check_dependencies.py
```


### Check running

```
python3 primer_site_extraction_software-main/main.py -h
```


### Commands

```
usage: main.py [-h] -g .fa/.gff [.fa/.gff ...] -p multi_fasta_file [-ip]
               [-md int] [-o path/to/output] [-c]

Welcome to Magphi! This program will extract sequences and possible
annotations within a set of insertion sequences or primers given as input.

optional arguments:
  -h, --help            show this help message and exit
  -g .fa/.gff [.fa/.gff ...], --input_genomes .fa/.gff [.fa/.gff ...]
                        Give the fasta or gff3 files. (gff3 files should
                        contain the genome fasta sequence)
  -p multi_fasta_file, --input_primers multi_fasta_file
                        Give the multi fasta containing the primers to be used
                        for extracting sequnces
  -ip, --include_primers
                        Argument to include the primers in the
                        sequence/annotations extracted [default: primers are
                        removed]
  -md int, --max_primer_distance int
                        The maximum distance with which primers will be
                        merged. This can often be set a bit higher than an
                        expected size of a region If no maximum distance is
                        wanted then set to 0 [default: 50,000bp]
  -o path/to/output, --output_folder path/to/output
                        Give path to output folder [default: current folder]
  -c , --cpu            Give max number of CPUs [default: 1]
  ```


### Input files

multi_fasta_file, must contain paired 'primer' sequences which are two sequences in the multi_fasta with the same FASTA header naming scheme (closest match if not exact)
examples
```
>phageA_1
ATGAAACAAATGTTTCTTTCATCGGCAATT.....
>phageA_2
ATGAAACAAATGTTTCTTTCATCGGCAATT.....
>spec_phage1
ATGAAACAAATGTTTCTTTCATCGGCAATT.....
>spec_phage2
ATGAAACAAATGTTTCTTTCATCGGCAATT.....
```
The matching of primers can be found in the output file: primer_pairing.tsv


### Output files

Folders containing extracted FASTA (and GFF if GFF input) sequence files for each primer pair supplied
summary files of all results

* inter_primer_distance.csv  -  Output matrix describing the number of hits of a primer set for each genome
* annotation_num_matrix.csv  -  Output matrix describing the number of annotations found in a region
* master_primer_evidence.csv  -  Output matrix describing the evidence behind a primer hit. (For more see section below)
* contig_hit_matrix.csv  -  Contains the number of primers from a pair that has hit each of the genomes. (columns are primer pairs and rows are * genomes)
* primer_pairing.tsv  -  File containing three columns. Firstly, the common name for a primer pair. Then the name of each primer in the pair.

#### When to expect an output
Depending on the evidence level for a hit different outputs can be expected.
* For an evidence level of 4 or below, and 7 no FASTA or GFF files will be outputted, as the program cannot determine what is potentially between or outside of primers
* For an evidence level of 5 and 6 FASTA files are guaranteed as a minimum output. GFF files can occur if input genomes are GFF and annotations can be found in the region extracted.  
Most often outputs will be split into two, one for each primer. So a maximum of four output files can come from a hit with an evidence level of 6, two FASTA files and two GFF files
* An evidence level of 8 gives one output file, a FASTA file. This is due to the two primers merging into a single region and no annotations being found in this region
* An evidence level of 9 gives two output files, a FASTA and a GFF file. This is due to the two primers merging into one region and that region containing annotations.


### Evidence levels for master_primer_evidence.csv:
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



### possible follow up steps

* CD-Hit
* Clinker
