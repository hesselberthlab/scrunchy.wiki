# Current pipeline

+ Extract UMIs and cell barcodes using `umitools`
+ Trim TSO and polyA on reads
+ Align to "genome" to `bowtie2` => BAM file
+ Per-cell / per-gene, need to add gene info to BAM file (hairpin-position).
+ Make bedgraph-like file: cell_barcode, hairpin-position, counts
+ Run cellranger on mRNA fraction, get cell barcode whitelist (`outs/genome/barcodes.tsv`)

### Notes

+ Need to examine background signal to see if there is utility 

# New `snakemake` pipeline

### Inputs

+ FASTQs

### Outputs

+ Hairpin data in MatrixMarket format