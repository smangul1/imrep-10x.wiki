
# Test

```
python ~/code/imrep-10x/barcode.py barcodes/03T3.txt R2/03T3_S48_L001_R2_001.fastq cdr3_per_read/full_cdr3_03T3_S48_L001_R1_001.fastq.txt test
```


```
Number of reads with full barcode 3060
Number of reads with full barcode mathing 2608
Number of reads with not-full barcode 3391
Number of reads with not-full barcode mathing 3099


```
# Check if number of reads per CDR3 is correct

```
03T3_S48_L001_R2_001,CCTAGAGATGGTAC,TCRA,CTAGAGATGGTAC,CAVSSLNQGAQKLVF,1,18
grep CAVSSLNQGAQKLVF cdr3_per_read/full_cdr3_03T3_S48_L001_R1_001.fastq.txt | wc -l
18
```

# Check if CDR3 per barcode are correctly assigned


```

```




