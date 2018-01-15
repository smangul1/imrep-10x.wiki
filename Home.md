ImReP.10x is a pipeline for assigning CDR3 clonotypes to barcode sequences 

Run ImReP.10x analysis by using the following commands:

```
python imrep-10x_step1.py example/03T3.txt example/03T3_S48_L001_R2_001.fastq example/full_cdr3_03T3_S48_L001_R1_001.fastq.txt  test
```

This will produce the following output:

```
test_raw_barcode.txt
test_raw_barcode2.txt
test_raw_barcode2_ed1.txt
test_raw_barcode_ed1.txt
```

Where
- test_raw_barcode.txt - exact match to the barcode
- test_raw_barcode2_ed1.txt - match to the barcode with edit distance 1


