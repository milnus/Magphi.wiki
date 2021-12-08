# Toy example
In the folder [Toy_example](https://github.com/milnus/Magphi/tree/main/Toy_example) you will find two folders. One contains two genomes from _Streptococcus pyogenes_ and a file containing known prophage insertion sites designated as per [_McShawn et al. 2019_](https://pubmed.ncbi.nlm.nih.gov/26866212/). These three files can be used for a test run of Magphi using a command line the following:  
``` Magphi -s Toy_example/Input_data/Seed_seqeunces.fasta -g Toy_example/Input_data/H293_genome.fasta Toy_example/Input_data/5448_genome.fasta -md 40000 -o Toy_example/test_output ```

This will run Mapghi with an intentionally low ```max distance``` and illustrate how Magphis evidence level can be used to get a grasp of what underlies the output.

In the Toy_output folder additional examples of output files like the ```seed_pairing.tsv``` ```inter_seed_distance.csv```, and ```contig_hit_matrix.csv``` are also available for comparison to the test and to get a handle of the output from Magphi.