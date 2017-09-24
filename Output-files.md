# Test

```
python ~/code/imrep-10x/barcode.py barcodes/03T3.txt R2/03T3_S48_L001_R2_001.fastq cdr3_per_read/full_cdr3_03T3_S48_L001_R1_001.fastq.txt test
```

# Fields

```
-  total_barcodes_R2
The number of distinct barcodes in the R2 file. Some of them may be different from the library barcodes due to mismatches

- intersection_barcodes
Number of barcodes with at least one CDR3 from TCRA and TCRB 

-  union_barcodes
Number of barcodes with at least one CDR3 from TCRA or TCRB 

- Total_TRA
Number of distinct CDR3 from TCRA

```
 