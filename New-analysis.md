# Second step per barcode 

```
python ~/collab/code/imrep-10x/imrep-10x_step2.py 0501CD8R_raw_barcode.txt test
```



# Group by barcodes

```
while read line;do python ~/collab/code/imrep-10x/barcode.py ../barcodes/${line}.txt ../data/${line}*R2* ../imrep.full/full_cdr3_${line}* test;done<../samples.txt 
```

## Problem 

- IOError: [Errno 2] No such file or directory: 'barcodes/0303CD3.txt'


# ImReP
```
while read line;do echo "python ~/collab/code/imrep/imrep.py --extendedOutput --fastq ../data/${line}.fastq.gz --noOverlapStep -c TRA,TRB ${line}.cdr3">run.${line}.sh;done<../sample.txt
```