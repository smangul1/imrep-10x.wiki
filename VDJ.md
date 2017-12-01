I first extract VDJ and then merge with file with CDR3 and barcodes

```
while read line; do  python ~/collab/code/imrep-10x/extract_vdj.py full_cdr3_${line}_R1_001.fastq.txt ${line}.vdj;done<samples.txt
```

Now i connect the perRead files and add V and J

```
while read line; do python ~/collab/code/imrep-10x/merge.py ../final/${line}_perRead.csv ${line}.vdj ${line}.imrep.csv;done<samples.txt 
```

results are here
/u/home/s/serghei/scratch_flash/10x_bladder/vdj