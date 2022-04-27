### What is SPUMONI?

- **SPUMONI** is a software tool for performing rapid read classifications. It is based on an index which you can build over a single or set of genomes. **SPUMONI** is optimized to work well with pan-genomes since they are often very repetitive. Once you have the index, you can either binary classify each read as being present in the database or not, or classify them as which group they came from if you specify which genomes are in which groups. More on the specifics can be found in the later sections.

***

### Key Intuition behind SPUMONI's classification approach

- **SPUMONI** uses matching statistics (MS) or pseudo-matching lengths (PML) to classify the reads. The key idea behind this approach is that typically **reads that are truly from the database will have longer MS/PMLs than average**.
- Therefore, comparing the distribution of MS/PML to a null distribution allows us to determine if the distribution is significantly larger than background "noise" which means the read was found in the database.