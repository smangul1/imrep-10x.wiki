I first extract VDJ and then merge with file with CDR3 and barcodes

```
while read line; do  python ~/collab/code/imrep-10x/extract_vdj.py full_cdr3_${line}_R1_001.fastq.txt ${line}.vdj;done<samples.txt
```