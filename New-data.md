```
while read line;do echo "python ~/collab/code/imrep/imrep.py --extendedOutput --fastq ../data/${line}.fastq.gz --noOverlapStep -c TRA,TRB ${line}.cdr3">run.${line}.sh;done<../sample.txt
```