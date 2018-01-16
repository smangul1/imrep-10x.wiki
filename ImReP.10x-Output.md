ImReP.10x outputs 

1. Raw output. CDR3s assigned to barcodes and corresponding reads. In total 4 such files are generated 

- toyExample.out_raw_barcode.txt. Using exact match of the barcode from `toyExample.R2.fastq` to database of barcodes. 
- toyExample.out_raw_barcode_ed1.txt. Using match with edit distance 1 of the barcode from `toyExample.R2.fastq` to database of barcodes.

And for internal usage another 2 files. 

- toyExample.out_raw_barcode2.txt
- toyExample.out_raw_barcode2_ed1.txt

An example of toyExample.out_raw_barcode.txt

```
chain,barcode,read,cdr3,flag
TRB,ATCTGTTGGGCAAG,M02564:19:000000000-G15E1:1:1101:5711:9409,CASSVRASETQYF,0
TRB,ATGACGTGATTCTC,M02564:19:000000000-G15E1:1:1102:12341:22633,CSVLPTGRYTEAFF,0
TRB,TTTCGAACCCCACT,M02564:19:000000000-G15E1:1:1101:10815:4207,CSARVAWSGYNEQFF,0
TRB,GTTAACCTAAGGTA,M02564:19:000000000-G15E1:1:1102:14923:12876,CASSLFQGNTEAFF,0
TRB,ATGACGTGATTCTC,M02564:19:000000000-G15E1:1:1102:14067:5676,CSVLPTGRYTEAFF,0
TRB,TGACTTTGGACGGA,M02564:19:000000000-G15E1:1:1102:6238:21306,CASSPYGNTIYF,0
```

2. Summary for each barcode is generated in 2 files

- toyExample.out.ed0.unique.CDR3.csv. Barcodes with exatly one CDR3 from TCRA and/or exatly one CDR3 from TCRB
- toyExample.out.ed0.multiple.CDR3.csv. Barcodes with multiple CDR3s 



Where
- test_raw_barcode.txt - exact match to the barcode
- test_raw_barcode2_ed1.txt - match to the barcode with edit distance 1

 
An example of test_raw_barcode.txt

```
sample,chain type, barcode, CDR3, nReads
test_raw,TCRB,TAGTACCTGAACTC,CASSLLTRSDEQFF,8
test_raw,TCRB,GCGGAGCTGGGATG,CASSSGTANQPQHF,11
test_raw,TCRA,CCCTTACTCTGACA,CASSLASLAVNTGELFF,6
test_raw,TCRA,CGCTAAGACACTTT,CASSLASLAVNTGELFF,6
test_raw,TCRA,GTGATGACTGTGCA,CASSLASLAVNTGELFF,6
```


