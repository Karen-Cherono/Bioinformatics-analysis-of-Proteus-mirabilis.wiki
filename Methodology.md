# Step 1:Read trimming
I used BBmap tools for read trimming and duplicate removal.

To install bbmap create the environment to avoid conflict `conda create -n bbmap`,
 
Activate the environment `conda activate bbmap`

Install the tool `conda install -n bioconda bbmap`

confirm installation `bbmap.sh`

## Trimming
 `bbduk.sh`\ "the trimming command"

  `in1=MHKILM790.R1.fastq.gz`\ "the first read"

  `in2=MHKILM790.R2.fastq.gz`\ "the second read"

  `out1=trimmed_reads/MHKILM790.R1.fastq.gz_trimmed.fastq.gz`\ "output file for the fist read"

  `out2=trimmed_reads/MHKILM790.R2.fastq.gz_trimmed.fastq.gz`\ "output for the second read"

  `ref=adapters`\ "refers to adapters in the bbmap kmer database"

  `ktrim=r`\ "trim kmers from the right side of the read"

  `k=23`\ "use a kmer length of 23 base pairs"

  `mink=11`\ "Allows shorter kmers towards the end of the read i.e 11 base pairs"

  `hdist=1`\ "allows one mismatch"

  `qtrim=rl`\ "Quality trim both right and left ends"

  `trimq=20`\ "trim any base with less than phred score 20"

  `minlen=50` "discard reads less than 50bp after trimming"

### Output
> Input             130064444reads     1934797874bases 

> Qtrimmed          2629314reads       89259731bases

> Ktrimmed          7445reads          165852bases

> Total removed     410570reads        91184195bases

> Results           12595874reads      1843613679
