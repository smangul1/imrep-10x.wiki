ImReP.10x is a pipeline for assigning CDR3 clonotypes to barcode sequences 

Run ImReP.10x analysis by using the following commands:

```
cd example
python ../imrep-10x_step1.py 03T3.txt example/03T3_S48_L001_R2_001.fastq full_cdr3_03T3_S48_L001_R1_001.fastq.txt  test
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

For any of the files or concatenated files run the second step:

```
python ../imrep-10x_step2.py test_raw.txt test2
```

This will produce the following output:

- test2.unique.CDR3.csv - CDR3 and corresponding barcodes for barcodes with one CDR3 sequence
- test2.multiple.CDR3.csv - CDR3 and corresponding barcodes for barcodes with multiple CDR3 sequence

One may further filter CDR3 based on the read support. By default, minimum 2 reads support is required 

- test2.unique.CDR3.csv
```
sample,chain type, barcode, CDR3, nReads
test_raw,TCRB,TAGTACCTGAACTC,CASSLLTRSDEQFF,8
test_raw,TCRB,GCGGAGCTGGGATG,CASSSGTANQPQHF,11
test_raw,TCRA,CCCTTACTCTGACA,CASSLASLAVNTGELFF,6
test_raw,TCRA,CGCTAAGACACTTT,CASSLASLAVNTGELFF,6
test_raw,TCRA,GTGATGACTGTGCA,CASSLASLAVNTGELFF,6
```



