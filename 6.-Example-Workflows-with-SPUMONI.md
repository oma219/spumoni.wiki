### Overview

This page shows some example workflows to show how you would run `spumoni` in different scenarios.

#### Scenario 1:

- Using a single FASTA file, applying minimizer digestion, and classifying using matching statistics

```
./spumoni build -r ecoli_genome.fa -M -P
./spumoni run -r spumoni_full_ref.bin -p reads.fa -M
```

#### Scenario 2:

- Using a single FASTA file, not using minimizer digestion, and classifying with pseudo-matching lengths and writing to report.

```sh
./spumoni build -r ecoli_genome.fa -M -P -n
./spumoni run -r ecoli_genome.fa -p reads.fa -P -c
```

#### Scenario 3:

- Using a list of FASTA files, using minimizer digestion, performing multi-class classification using matching statistics, and writing to report.

```sh
./spumoni build -i file_list.txt -b /path/to/build/dir -M -P 
./spumoni run -r spumoni_full_ref.bin -p reads.fa -d -M -c
```

#### Scenario 4:

- Using a list of FASTA files, not using minimizer digestion, performing multi-class classification using pseudo-matching lengths, and writing to report.

```sh
./spumoni build -i file_list.txt -b /path/to/build/dir -M -P -n
./spumoni run -r spumoni_full_ref.fa -p reads.fa -d -P -c
```
