# Step 1:Read trimming
Used BBmap tools for read trimming and duplicate removal.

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
MHKILM790.R1.fastq.gz_trimmed.fastq.gz

MHKILM790.R2.fastq.gz_trimmed.fastq.gz

> Input             130064444reads     1934797874bases 

> Qtrimmed          2629314reads       89259731bases

> Ktrimmed          7445reads          165852bases

> Total removed     410570reads        91184195bases

> Results           12595874reads      1843613679


# Step 2:Quality of raw reads
Used Fastqc to access the quality of trimmed raw reads.

Creating an environment for the tool `conda create -n Fastqc`

Activating the environment `conda activate Fastqc`

installing the tool `conda create -n fastqc -c bioconda -c conda-forge fastqc`

Confirming installation `Fastqc --version`

creating the output directory for Fastqc results `mkdir -p fastq-reports`

## Fastqc
`for FILE in trimmed_reads/*.fastq.gz;` "For any file in the specified directory with an extension *.fastq.gz"

`do` 
   
`fastqc -o fastqc_reports "$FILE";` "fast qc command and the output directory"

`done`

### Output
[fastqc report](https://www.google.com/search?sca_esv=73a2acdb8bd961fc&rlz=1C1GCEU_enKE1144KE1145&sxsrf=APpeQnu5SMUM8knGUX4y2uBWgwj6DXovZQ:1788167030979&udm=2&fbs=ABfTbFVyMZGZf1hfvX9uKjN_-G8cn05EoNqnRUpRtqDK_L3JtT8660sOZrehnVacdVZ6RjTwyooNuOSWPTI-tbhHtsd4rSbZGhgjMQUDBH8g9aktJzAkKARwY652_hexAy0gtUTHKL6FuoXWG3hxnUFRZcpGo77M0jy5n6-vcn5qAkOo-zN6B3ki4jgaI_ZRRoA2FkaZP6G4eVypEXWRjAMCxTqMxoynTg&q=an+html+report+for+a+short+read+fastqc+assembly+with+q+scores+aroug+38&sa=X&ved=2ahUKEwj5v7ilwcqWAxUm9gIHHTnpLFEQtKgLegQIFhAB&biw=1280&bih=585&dpr=1.5#sv=CAMSURoyKhBlLVpsTkxRVjZLWkdjV19NMg5abE5MUVY2S1pHY1dfTToOUEJDem56bWJpVFUtSU0gBCoXCgFzEhBlLVpsTkxRVjZLWkdjV19NGAEwARgHIJnS05gFSggQARgBIAEoAQ)

# Step 3:Duplicate Removal
Used bbmap tools 'Clumpify' to deduplicate the reads
Making a directory for deduplicated reads or clumpify results `mkdir -p dedup_reads`

## deduplicating
 `clumpify.sh` "deduplication command" 

 `in1=MHKILM790.R1.fastq.gz_trimmed.fastq.gz` "input read1"

 `in2=MHKILM790.R2.fastq.gz_trimmed.fastq.gz` "input read2" 

 `out1=MHKILM790.R1.fastq_dedup.fastq.gz` "directory for read1 output" 

 `out2=MHKILM790.R2.fastq_dedup.fastq.gz` "directory for read2 output" 
 
 `dedupe` "deduplication command"  

 `threads=6` "used 6 threads for efficiency"

### Output
MHKILM790.R1.fastq_dedup.fastq.gz  

MHKILM790.R2.fastq_dedup.fastq.gz

> Reads in                976904

> Clumps formed           85837
         
> Reads out               934838

> Base out                135878771

> Time                   "Time taken"

# step 4:Assembly
Used spades for read assembly.

Creating an environment `conda create -n spades`

Activating the environment `conda activate spades`

Instaling the tool `conda install -c bioconda -c conda-forge spades`

Confirming installation `spades --version`

Creating a directory for assembly output `mkdir -p sades_assemblies`

## Assembly
  `spades.py` "Assembly command since its a python tool" 
 
  `-1 MHKILM791.R1.fastq_dedup.fastq.gz` "read1 input" 
 
  `-2 MHKILM791.R2.fastq_dedup.fastq.gz` "read2 input" 
  
  `-o MHKILM791_assemblies` "output directory"

### Output
> before_rr.fasta 

> input_dataset.yaml
  
> run_spades.sh
    
> spades.log

> assembly_graph.fastg 
                     
> contigs.paths 
                  
> run_spades.yaml  

> assembly_graph_after_simplification.gfa 
          
> scaffolds.fasta

> assembly_graph_with_scaffolds.gfa 

# Step 5:Visualization 
Used bandage to visualize the assemblies
 
Creating its environment `conda create -n Bandage`

Activating the environment `conda activate Bandage`

Installing the tool `conda install -c bioconda -c conda-forge bandage`

Confirming installation `Bandage --version`

Visualization command `Bandage`

## Bandage usage
> File

> Load graph

> Locate <assembly_graph.fastg>

> Draw graph

### Output
[Bandage image](https://www.google.com/search?sca_esv=73a2acdb8bd961fc&rlz=1C1GCEU_enKE1144KE1145&sxsrf=APpeQnsWaYTkNZUG6y6nlmaDl2hfyJF1rQ:1788166757845&udm=2&fbs=ABfTbFVyMZGZf1hfvX9uKjN_-G8c4u0nXx4bEIpwm1lnNH832a9BVCEiB2iPJNekNderQwJGZIG7YID1eBGNWasq2rzBIURiSCrdR156KVg_RXap7vnQU6QWmnWBznGVLK1G8RwKqb-b0QkaxkRO53Vx9o9L0b01hd_HGGlFoXR7dmdh0VaDVpBgWjPrUFHsZjzf4g6qRX4ADcn_9t0ACqu4LRiuKkxwCA&q=bandage+output+for+a+short+read+assembly&sa=X&ved=2ahUKEwit1JmjwMqWAxVk5AIHHcOvAEMQtKgLegQIFxAB&biw=1280&bih=585&dpr=1.5#sv=CAMSURoyKhBlLW82Y0NZV0NCQXdqRFRNMg5vNmNDWVdDQkF3akRUTToOUURfWE1PcXl6VlN4Nk0gBCoXCgFzEhBlLW82Y0NZV0NCQXdqRFRNGAEwARgHIJS8pKEGSggQARgBIAEoAQ)

# Step 6:Assembly Quality
Used Quast version 5.3.0 to access quality of assembled reads

Creating its environment `conda create -n Quast`

Activating the environment `conda activate Quast`

Installing the tool `conda install -c bioconda -c conda-forge quast`

Confirming installation and usage `Quast --help`


## Quast command 
`quast.py` "Quast command"
 
`home/karen/PM_raw_reads/spades_assemblies/MHKILM793_assemblies/contigs.fasta` "Path to the assembled fasta file" 

`-o MHKILM793_quast_results` "Directory for the quality results results"

### Output
> basic_stats
 
> report.html 
 
> report.tex
  
> report.txt 
           
> quast.log 
     
> report.pdf
    
> report.tsv  

| Assembly | contigs |
|---|---:|
| contigs (>= 0 bp) | 151 |
| contigs (>= 1000 bp) | 44 |
| contigs (>= 5000 bp) | 39 |
| contigs (>= 10000 bp) | 37 |
| contigs (>= 25000 bp) | 32 |
| contigs (>= 50000 bp) | 18 |
| Total length (>= 0 bp) | 4073084 |
| Total length (>= 1000 bp) | 4051252 |
| Total length (>= 5000 bp) | 4040135 |
| Total length (>= 10000 bp) | 4025699 |
| Total length (>= 25000 bp) | 3941233 |
| Total length (>= 50000 bp) | 3473244 |
| contigs | 52 |
| Largest contig | 567982 |
| Total length | 4055884 |
| GC (%) | 38.48 |
| N50 | 186270 |
| N90 | 38512 |
| auN | 265286.1 |
| L50 | 6 |
| L90 | 23 |
| N's per 100 kbp | 0.00 |

# Step 7:Genome annotation
Used proka to annotate the genomes.

Creating its environment `conda create -n prokka`

Activating the environment `conda activate prokka`

Installing the tool `conda install prokka`

Confirming installation `prokka --version`

## Prokka usage
`prokka` "annotation comand" 

`--outdir MHKILM790_prokka_results` "Directory for the annotatio output"
 
`MHKILM790_contigs.fasta` "input file"
### Output
> PROKKA_08042026.tsv

> PROKKA_08042026.txt

| locus_tag | ftype | length_bp | gene | EC_number | COG | product |
|---|---|---:|---|---|---|---|
| FNBMNFLN_00001 | CDS | 657 | flgA | | | Flagella basal body P-ring formation protein FlgA |
| FNBMNFLN_00002 | CDS | 414 | flgB | | | Flagellar basal body rod protein FlgB |
| FNBMNFLN_00003 | CDS | 405 | flgC | | | Flagellar basal-body rod protein FlgC |
| FNBMNFLN_00004 | CDS | 801 | flgD | | | Basal-body rod modification protein FlgD |
| FNBMNFLN_00005 | CDS | 1221 | flgE | | | Flagellar hook protein FlgE |
| FNBMNFLN_00006 | CDS | 756 | flgF | | | Flagellar basal-body rod protein FlgF |
| FNBMNFLN_00007 | CDS | 783 | flgG | | | Flagellar basal-body rod protein FlgG |
| FNBMNFLN_00008 | CDS | 744 | flgH | | | Flagellar L-ring protein |
| FNBMNFLN_00009 | CDS | 1107 | flgI | | | Flagellar P-ring protein |

# Step 8:MLST
Creating its environment `conda create -n MLST`

Activating the environment `conda activate MLST`

Confirming installation `MLST --version`
## MLST usage
Navigate to the directory with the fasta files
 
 `mlst` "run mlst"
 `_contigs.fasta*.fasta` "on any file with the specified extension"

 `>` "move the outputs to"

 `mlst_results.tsv` "the output directory"
### Output
mlst_results.tsv

MHKILM790_contigs.fasta | proteus | ST | atpD(43) | dnaJ(86) | mdh(71) | pyrC(47) | recA(19) | rpoD(29)
-- | -- | -- | -- | -- | -- | -- | -- | --
MHKILM791_contigs.fasta | proteus | - | atpD(43) | dnaJ(~153) | mdh(97) | pyrC(58) | recA(35) | rpoD(42)
MHKILM792_contigs.fasta | proteus | 418 | atpD(1) | dnaJ(72) | mdh(6) | pyrC(94) | recA(19) | rpoD(39)
MHKILM793_contigs.fasta | proteus | 186 | atpD(43) | dnaJ(72) | mdh(6) | pyrC(126) | recA(19) | rpoD(34)
MHKILM794_contigs.fasta | proteus | 547 | atpD(42) | dnaJ(72) | mdh(10) | pyrC(67) | recA(19) | rpoD(20)
MHKILM795_contigs.fasta | proteus | - | atpD(43) | dnaJ(81) | mdh(48) | pyrC(154) | recA(~33) | rpoD(68)

# Step 9:Antimicrobial Resistance
Used AMRfinder to screen for AMR genes.
Creating its environment ` conda create -n amrfinder`

Activating the environment `conda activate amrfinder`

Installing amfrinder `conda install -c bioconda amrfinder`

Installing its database `conda install -c conda-forge -c bioconda --strict-channel-priority ncbi-amrfinderplus`

## AMRfinder usage
`amrfinder -n` "Running the tool using nucleotides as the input"
 
`MHKILM791_contigs.fasta` "the fasta file input"

`>` "Move the results to"

 `MHKILM791_amr_results` "the output file"

### Output
MHKILM790_amr_results.tsv  MHKILM792_amr_results.tsv

Protein id | Contig id | Start | Stop | Strand | Element symbol | Element name | Scope | Type | Subtype | Class | Subclass | Method | Target length | Reference sequence length | % Coverage of reference | % Identity to reference | Alignment length | Closest reference accession | Closest reference name | HMM accession | HMM description
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
NA | NODE_3_length_420013_cov_16.174953 | 250862 | 252055 | - | tet(J) | tetracycline efflux MFS transporter Tet(J) | core | AMR | AMR | TETRACYCLINE | TETRACYCLINE | BLASTX | 398 | 398 | 100 | 98.99 | 398 | WP_004245621.1 | tetracycline efflux MFS transporter Tet(J) | NA | NA
NA | NODE_6_length_186270_cov_14.319792 | 118904 | 119554 | + | catA4 | type A-4 chloramphenicol O-acetyltransferase | core | AMR | AMR | PHENICOL | CHLORAMPHENICOL | BLASTX | 217 | 217 | 100 | 97.24 | 217 | WP_063843208.1 | type A-4 chloramphenicol O-acetyltransferase | NA | NA

# Step 10:Virulence screening
Used Abricate for virulence genes screening.

Creating its environment `conda create -n abricate`

Activating the environment `conda activate abricate`

Installing the tool `conda install -c conda-forge -c bioconda abricate`

Confirming installation `abrivate --version`

## Abricate usage
`abricate --db vfdb` "Running abricate using the virulence finder database"
 
`MHKILM791_contigs.fasta` "The input file" 

`>` "Redirect the output to"

`MHKILM791_VFDB_results` "Output directory"
### Output
MHKILM790_VFDB_results  MHKILM792_VFDB_results

| FILE | SEQUENCE | START | END | STRAND | GENE | COVERAGE | COVERAGE_MAP | GAPS | %COVERAGE | %IDENTITY | DATABASE | ACCESSION | PRODUCT | RESISTANCE |
|---|---|---:|---:|:---:|---|---|---|---|---:|---:|---|---|---|---|
| MHKILM791_contigs.fasta | NODE_2_length_435426_cov_59.924865 | 397227 | 398093 | - | yopJ/yopP | 1-867/867 | ========/====== | 2/2 | 99.88 | 88.59 | vfdb | NP_395205 | (yopJ/yopP) type III secretion system effector YopP/YopJ acetyltransferase [TTSS (VF0140)] [Yersinia pestis CO92] | 

# Step 11:Plasmid Replicon Screening
Used Plamid finder within abricate to screen for the plasmid replicons.

## Plasmidfinder usage
`abricate --db plasmidfinder` "Running plasmid finder using the plasmid finder database" 

`MHKILM795_contigs.fasta` "Input file" 

`> ` "redirect the output to"

`MHKILM795_plasmidfinder_results` "output directory"
### Output
 MHKILM790_plasmidfinder_results

 MHKILM791_plasmidfinder_results

| FILE | SEQUENCE | START | END | STRAND | GENE | COVERAGE | COVERAGE_MAP | GAPS | %COVERAGE | %IDENTITY | DATABASE | ACCESSION | PRODUCT | RESISTANCE |
|---|---|---:|---:|:---:|---|---|---|---|---:|---:|---|---|---|---|
| MHKILM795_contigs.fasta | NODE_1969_length_153_cov_3.526316 | 18 | 146 | - | Col3M_1 | 29-157/157 | `..============` | 0/0 | 82.17 | 90.70 | plasmidfinder | JX514065 | Col3M_1__JX514065 | |
| MHKILM795_contigs.fasta | NODE_2306_length_148_cov_26.690141 | 8 | 136 | + | Col3M_1 | 29-157/157 | `..============` | 0/0 | 82.17 | 91.47 | plasmidfinder | JX514065 | Col3M_1__JX514065 | |
| MHKILM795_contigs.fasta | NODE_2919_length_139_cov_19.758065 | 6 | 134 | + | Col3M_1 | 29-157/157 | `..============` | 0/0 | 82.17 | 91.47 | plasmidfinder | JX514065 | Col3M_1__JX514065 | |
| MHKILM795_contigs.fasta | NODE_771_length_705_cov_5559.777070 | 515 | 669 | - | Col3M_1 | 3-157/157 | `========/======` | 2/2 | 98.09 | 87.82 | plasmidfinder | JX514065 | Col3M_1__JX514065 | 

























       






