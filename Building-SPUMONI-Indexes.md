### Overview

There are two main approaches to build a SPUMONI index: (1) using a single FASTA file, or (2) providing a list of files. Using the second approach allows users to specify groups of genomes in order to perform multi-class classification. Before discussing how to build the index in these two approaches, there are a handful of command line options that are worth mentioning:

**Relevant command-line options used:**
- `-M`: builds an index that can be used for **computing matching statistics (MS)**. It will result in three files with the following extensions: `*.ms`, `*.slp`, and `*.msnulldb`.
- `-P`: builds an index that can be used for **computing pseudo-matching lengths (PML)**. It will result in two files with the following extensions: `*.spumoni`, and `*.pmlnulldb`.
- `-n`: tells `spumoni` to not apply a minimizer digestion to the input sequence. It will build an index for the FASTA file directly.
- `-d`: builds a data-structure called the document array which is needed if you would like to perform multi-class classification.

***

### Building from single FASTA file

This approach is pretty straight forward. To build both a MS and PML indexes, you can run the following command:

```sh
./spumoni build -r <ref_file> -M -P
```

If you would only like one of the indexes, you can remove the relevant option. Also, if you would like to build one index at a time, you can run `spumoni` with the `-k` option to keep all the relevant intermediate files needed for the build process. The build process will result in a handful of index files that will be used by the run process, you can refer above to see the file extensions you should see.

***

### Building from a list of files

This approach is convenient if you have a collection of genomes that you would like to build an index over and/or want to group genomes into groups and classify the reads into those groups. Firstly, we will go over how to organize your list of files for `spumoni` to understand how to build the index.

Here is example of a file-list. Each line starts with a path to a FASTA file you want to index, and it followed by space, then am id number corresponding to a class. The id numbers must start at 1, and increment by 1 as you move from group to group. If you do not want to perform multi-class classification, you do not need to specify the id number of each line, it can just be the path.

```
/path/to/genomes/ecoli_1.fa 1
/path/to/genomes/ecoli_2.fa 1
/path/to/genomes/salmonella_1.fa 2
/path/to/genomes/salmonella_2.fa 2
/path/to/genomes/human_1.fa 3
/path/to/genomes/human_2.fa 3
```

Now, in terms of how to run `spumoni` to build the index using a file-list. You can refer to the command below. In addition to the `-i` option, you will have to specify an output directory where the index will be build using the `-b` option.

```sh
./spumoni build -i <file_list> -b <output_dir> -M -P
```

***
