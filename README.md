
<p align="center">
<!--<img src="https://github.com/salejandro/Comparative-Genomics-MGG/blob/main/images/master2.png">-->
<!--<img src="https://github.com/salejandro/Comparative-Genomics-MGG/blob/main/images/master26.png">-->
   <img src="https://github.com/salejandro/Comparative-Genomics-MGG/blob/main/images/master-gg-2026.jpg">
</p>


# COMPARATIVE GENOMICS (2026-2027)

# Computer Lab

Instructors: **Edmund R.R. Moody & Alejandro Sánchez**  

</br>

## Introduction

The objective of these sessions is to increase your understanding of the main concepts behind evolutionary inference by doing some practical work with a small representation (just a few examples) of the state-of-the-art computational tools to estimate phylogenetic relationships between genes or genomes, and to infer the functional consequences of mutations in these sequences. This fundamental knowledge has great importance and applicability in genetic and biomedical research, and in biodiversity studies.

The biological model used in this practices are **sarbecoviruses**, and more specifically, a group of viruses closely related with SARS-Cov2 (the the type 2 coronavirus that causes severe acute respiratory syndrome) (part 1), and the BA.1 sublineage of the SARS-CoV2 variant of concern (VOC) named as (the original) **Omicron** (part 2).

</br>
</br>

<p align="left">
<img src="https://github.com/salejandro/Comparative-Genomics-MGG/blob/main/images/41392_2021_653_Fig1_HTML.webp" width="900" heigh="900">
</p>

> **Fig. 1** Schematic diagrams of the SARS-CoV-2 virus particle (a) and genome (b). The genome encodes sixteen nonstructural proteins (nsp1–11, 12–16) and six accessory proteins. Plpro: papain like protease, 3CLPro: 3C-like proteinase, *__RdRp: RNA-dependent RNA polymerase__*, Hel:
Helicase, *__S: spike__*. From [Zang et al. (2021)](https://www.nature.com/articles/s41392-021-00653-w).

</br>

In the first part of this practice, you will reconstruct the phylogenetic relationships of a group of sarbecoviruses using different markers (i.e. different virus genes). This analysis is very illustrative of the different evolutionary rates of viral genes, as well as of the mosaic nature of the genomes of viruses such as the SARS-CoV2, which originated after recombination between different strains of sarbecoviruses. 

In the second part, you will first infer the effect on virus fitness of the missense mutations (amino acid replacements) accumulated in the sublineage BA.1 of Omicro. Then, you will compare this effect with the impact of missense mutations in the same positions but prior to the emergence of this variant (i.e., all SARS-CoV-2 near full-length genome sequences of all previous variants, which were present in GISAID on 21/11/2021 and that passed some quality control checks; [Martin et al. 2022](https://academic.oup.com/mbe/article/39/4/msac061/6553617)). This analysis in an example of how the accumulation of mutations with individual fitness costs (deleterious effects) but adaptive when appear in combination with other neutral or deleterious mutations, could alter the function of a protein (Spike) while remained completely undetected despite the unprecedented global genomic surveillance efforts..

</br>
</br>

<p align="left">
<img src="https://github.com/salejandro/Comparative-Genomics-MGG/blob/main/images/clades.png" width="1100" heigh="1100">
</p>

> **Fig. 2** Frequency of the different SARS-CoV2 variants (colored by clade) at different time points as given in the Latest global SARS-CoV-2 analysis with GISAID data ([Nextstrain SARS-CoV-2 resources](https://nextstrain.org/ncov/gisaid/global/all-time); last accessed 10/11/2024). The sublineage BA.1 of Omicron (the first -standard- sublineage of Omicron variant discovered) correspond to the clade 21K.

</br>

---

## The command line terminal (CLT)

If you are not familiarized with the terminal app in Linux based operating systems, please take a look at this [introductory manual](https://ubuntu.com/tutorials/command-line-for-beginners#1-overview)

___

## Data

The genome sequences for this practice were retrieved either from [GenBank](https://www.ncbi.nlm.nih.gov/genbank/) or [GISAID](https://gisaid.org/) databases and correspond to:

1.  The genomic sequences of the 17 sarbecoviruses used for Figure 1 in [Temmam et al. (2022)](https://www.nature.com/articles/s41586-022-04532-4)

2.  A subset of 4717 high-quality genomes of the BA.1
variant (Omicron) collected world wide between 05/01/2020 and 22/06/2022. You can find the metadata associated with these genomes in the file BA.1.metadata, and the instructions for retrieve these sequences in the file [GISAID-BA.1-sequences.md](https://github.com/salejandro/Comparative-Genomics-MGG/blob/main/GISAID-BA.1-sequences.md).

### Data files availability:

All genome sequences will be available in the _/data_ folder of the docker image (see below). 

___

## Software

<p align="center">
<img src="https://github.com/salejandro/Comparative-Genomics-MGG/blob/main/images/docker.png" height="50">
</p>

</br>

Before starting the exercise, **make sure you have the course Docker image available on your local machine**.    

Instructions for downloading and setting it up can be found [here](https://www.ub.edu/molevol/Docencia/CG-MGG/docker-instructions-MGG.html).

</br>

> **IMPORTANT WARNING: In general, bioinformatics programs for manipulating and analyzing genomic data are only available for Linux (and to a lesser extent for MacOS). It is strongly recommended to switch to a Unix-based operating system to work with omics data**.


</br>
   
Here are some useful commands for working with containers and images:

> `docker run -it --name CONTAINER_NAME -v SHARED_FOLDER:/CONTAINER_FOLDER repository/image:tag`, to launch a container (for more details, see the instructions provided [here](https://www.ub.edu/molevol/Docencia/CG-MGG/docker-instructions-MGG.html)).     
> `exit`, to exit a container.
> </br>      
> Once you are outside the container:       
> `docker stop CONTAINER_NAME`, to stop a container.  
> `docker ps -a`, to list containers (to know, for example, containers names).   
> `docker rm CONTAINER_NAME`, to remove a container.    
> `docker start CONTAINER_NAME`, to start a stopped container (this command only starts the container, see the next command).    
> `docker exec -it CONTAINER_NAME /bin/bash`, to run the started container (see command above).    
> `docker rmi IMAGE_ID`, to remove images (use _docker images_ to know the IMAGE_ID).   
> `docker system prune -a`, to remove all images.     

</br>

The image contains all of the software and tools that you need to complete the exercises:

<p align="center">
<img src="https://github.com/salejandro/Comparative-Genomics-MGG/blob/main/images/python.png" height="60">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://github.com/salejandro/Comparative-Genomics-MGG/blob/main/images//mafft.png" height="40">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://github.com/salejandro/Comparative-Genomics-MGG/blob/main/images/iqtree.png" height="70">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://github.com/salejandro/Comparative-Genomics-MGG/blob/main/images/raxmlng.png" height="30">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://github.com/salejandro/Comparative-Genomics-MGG/blob/main/images/hyphy.jpg" height="70">
</p>

---

## Part 1. Phylogenetic analyses

Phylogenomics aims at establishing the evolutionary relationships between organisms using genome data. However, not all parts of a genome evolve at the same rate or completely independently since their split from a common ancestor, due to, for example, past recombination events or strong positive selection acting deferentially on particular genes and lineages. These scenarios may cause phylogenies to reflect different histories across the genome. Sarbecoviruses genomes, including SARS-CoV2, are not an exception. At least 15 recombination fragments have been identified when comparing most relevant sarbecoviruses. In fact, SARS-CoV-2 show recombination events from different donor sarbecoviruses strains, some of them spanning functionally important domains of the protein Spike, which point to their putative adaptive nature.

</br>
</br>

<p align="left">
<img src="https://github.com/salejandro/Comparative-Genomics-MGG/blob/main/images/recomb.png" width="1500">
</p>

> **Fig. 3.** Recombination events estimated in the evolutionary history of sarbecoviruses. Modified from [Temmam et al. (2022)](https://www.nature.com/articles/s41586-022-04532-4).

</br>

To illustrate the different evolutionary history of some viral genome regions, you will conduct a ML phylogenetic analysis of the nucleotide sequences of two recombination fragments: the fragment that encodes, among others, the RNA-dependent RNA polymerase (RdRp) and the Helicase of the virus (fragment 7 in Fig. 3), and the fragment that encodes most of the S-gene, including the Receptor Binding Domain, RBD (fragment 11 in Fig.3), of representative human, bat, and pangolin sarbecoviruses. These two fragments encode proteins with very different functions, which is clearly reflected in their contrasting evolutionary rates.

### Workflow:

1.  First, you have to trim down sarbecoviruses genomic sequences to the recombination fragment neighborhood using a `Python` script:

      ```bash
      FILE="sarbecoviruses.fasta" # rename accordingly
      
      # Fragment 7:
      python3 scripts/filter-sites.py data/$FILE  12000,18000 > ${FILE}.f7.fasta
   
      # Fragment 11:
      python3 scripts/filter-sites.py data/$FILE  22000,25000 > ${FILE}.f11.fasta
      
      ``` 
 </br>
 
2.  Now, you can build a multiple sequence alignment for each fragment using `mafft`:
   
      ```bash
      mafft ${FILE}.f7.fasta > ${FILE}.f7.msa
      mafft ${FILE}.f11.fasta > ${FILE}.f11.msa
      
      ``` 
 </br>
 
3.  You will use `iqtree` to obtain ML phylogenetic trees based on the nucleotide sequences from these regions:

      ```bash
      iqtree -s ${FILE}.f7.msa -m GTR+I+G4+F -bb 1000
      iqtree -s ${FILE}.f11.msa -m JC+F -bb 1000
      
      ``` 
      > You can use a local application like [figtree](https://github.com/rambaut/figtree/releases) or an online tool like [iTOL](https://itol.embl.de/upload.cgi) to visualize the trees. REMEMBER that you can recuperate the files with results from the container to your computer with the command `docker cp CONTAINER_ID:/home /PATH_TO_/YOUR_LOCAL_FOLDER/`.

 </br>

4. For comparison purposes, you will also built a tree based on a protein sequence aligment of the Receptor Binding Domain (RBD) of Spike. This poorly conserved across sarbecoviruses region is part of the protein Spike and is the domain that binds ACE2 receptors to entry into human cells:

   + To trim down Sarbecovirues sequences to the RBD neighborhood using a `Python` script:
      
      ```bash
      python3 scripts/filter-sites.py data/${FILE} 22000,24000 > ${FILE}.RBD.raw
      
      ```
   + To map trimmed Sarbecovirus sequences to the RBD nucleotide sequences of the SARS-CoV2 reference ([NC_045512](https://www.ncbi.nlm.nih.gov/nuccore/NC_045512)), using a codon alignment algorithm:
   
      ```bash
      REF="data/RBD.reference"
      bealign -r ${REF} ${FILE}.RBD.raw ${FILE}.RBD.bam   
      bam2msa ${FILE}.RBD.bam ${FILE}.RBD.msa 
      
      ```
      > This step allows to delimit the alignment to only the coding region of RBD. The output of bealing is in [BAM format](https://samtools.github.io/hts-specs/SAMv1.pdf). The tool `bam2msa`converts the BAM file to FASTA format
   
   + To translate coding sequences to amino acid sequences:
         
      ```bash 
      transeq -sequence $FILE.RBD.msa -outseq ${FILE}.RBD.prot 
      
      ```
   
   + To align RBD protein sequences:
   
      ```bash
      mafft $FILE.RBD.prot > $FILE.RBD.prot.align   
      
      ```
   
   + To obtain the ML phylogenetic trees of the RBD protein region of sarbecoviruses:
   
      ```bash
     # 1:
     iqtree -s sarbecoviruses.fasta.RBD.prot.align -st AA -m LG4M+G4 -bb 1000
     # 2:
     cp sarbecoviruses.fasta.RBD.prot.align sarbecoviruses.fasta.RBD.prot.align_dup
     iqtree -s sarbecoviruses.fasta.RBD.prot.align_dup -st AA -m TEST -bb 1000
     ```

> We strongly recomend to create a new folder and move all the files generated in this first part to this folder (e.g. `mkdir part1_results` and then `mv sarbecoviruses.* part1_results`
---

## Part 2. Analysis of selection in the BA.1 sublineage

In the second part of the practice, we focus on identifying Spike amino-acid positions (codon sites) that exhibit evolutionary patterns differing between the Omicron BA.1 sublineage and other SARS-CoV-2 lineages circulating prior to Omicron’s emergence. **Particular emphasis is placed on the 14 sites that previously evolved under strong negative selection or neutral evolution, 13 of which are grouped into three distinct clusters**. The goal of this analysis is to understand how such a large number of amino-acid changes could have accumulated at these sites without being detected, despite the unprecedented scale of global genomic surveillance. You will first use the codon-substitution models implemented in the *hyphy* package to estimate the functional constraints acting on non-synonymous sites in this gene after the emergence of Omicron. Then, you will compare your results with those already available from equivalent analyses performed on non-Omicron genomes (Table 1).

</br>

v**Table 1**. Frequencies and selective regimes in non-Omicron SARS-CoV-2 genomes of the 30 Spike amino acid mutations relative to Wuhan-Hu-1 (modified from [Martin et al. 2022](https://academic.oup.com/mbe/article/39/4/msac061/6553617)). Since the length of the Spike protein is highly conserved across the BA.1 sequences, the numbering of the positions in the table will match that of the alignment that your will use in this practice.<\sub>

<p align="center">
<img src="https://github.com/salejandro/Comparative-Genomics-MGG/blob/main/images/table_non-omicron_sites.png" width="1200">
</p>

</br>

<p align="center">
<img src="https://github.com/salejandro/Comparative-Genomics-MGG/blob/main/images/spike_selection.png" width="800">
</p>

<sub>**Figure x**. Figure. Distribution of Omicron BA.1 Spike mutations relative to Wuhan-Hu-1. Red indicates sites under positive selection, blue indicates sites under negative selection or no detectable selection in pre-Omicron lineages, and black indicates insertions and deletions. Thirteen of the fourteen blue sites are grouped into three clusters (modified from [Martin et al. 2022](https://academic.oup.com/mbe/article/39/4/msac061/6553617))<\sub>


</br>

### Workflow:

1.  You have first to trim down genomic sequences to the S-gene neighborhood using a `Python` script:

      ```bash
      FILE="omicron-BA1.fasta" # rename accordingly
      python3 scripts/filter-sites.py data/$FILE  20000,26000 > ${FILE}.S.raw
      
      ``` 
   > You trim sequences to this wide range be sure to include the whole S-gene of all the sequences
   
</br>

2.  Then, you will use `bealign` to align trimmed Sarbecovirus sequences to the S-gene of the SARS-CoV2 reference ([NC_045512](https://www.ncbi.nlm.nih.gov/nuccore/NC_045512)), using a codon alignment algorithm:

      ```bash
      bealign -r CoV2-S ${FILE}.S.raw ${FILE}.S.bam
      bam2msa ${FILE}.S.bam ${FILE}.S.msa
      
      ```
      > This step allows to delimit the alignment to only the coding region of the S-gene (which is already available as an option for -r in `bealign`)

</br>

3.  Because selection analyses gain no or minimal power from including identical or very similar sequences, you will filter BA.1 sequences using pairwise genetic distances. To do that, you will use some `Python` scripts and the program `tn93`:

      + To identify and remove all identical sequences up to ambiguous nucleotides:
         ```bash
         python3 scripts/exact-copies.py  ${FILE}.S.msa > ${FILE}.u.clusters.json
         python3 scripts/cluster-processor.py ${FILE}.u.clusters.json > ${FILE}.S.u.fas
         
         ```

      + To identify and remove all remaining sequences that are within t= 0.0 ([Tamura-Nei 93](https://pubmed.ncbi.nlm.nih.gov/8336541/) distance) genetic distance:
         ```bash
         tn93-cluster -t 0.0 ${FILE}.S.u.fas > ${FILE}.t0.clusters.json
         python3 scripts/cluster-processor.py ${FILE}.t0.clusters.json > ${FILE}.S.all.fas
         
         ```

      + To reduce the set of sequences to clusters that are all within t=0.00075 distance of one another:
         ```bash
         tn93-cluster -t 0.00075 ${FILE}.S.all.fas > ${FILE}.t1.clusters.json
         python3 scripts/cluster-processor.py ${FILE}.t1.clusters.json > ${FILE}.S.uniq.fas
         
         ```

      + To identify and remove outliers, low quality or misclassified sequences that are t=0.002 away from the gererated clusters:

         ```bash
         tn93-cluster -t 0.002 ${FILE}.S.uniq.fas > ${FILE}.t2.clusters.json
         python3 scripts/cluster-processor.py ${FILE}.t1.clusters.json ${FILE}.t2.clusters.json > ${FILE}.S.uniq-all.fas 2> ${FILE}.S.blacklist.txt
         
         ```
   
      + Finally, to build a majority consensus for each remaining cluster and remove clusters that comprise fewer than 3 sequences:
         ```bash
         python3 scripts/cluster-processor-consensus.py 3 ${FILE}.S.msa ${FILE}.S.uniq-all.fas ${FILE}.t1.clusters.json ${FILE}.t0.clusters.json ${FILE}.u.clusters.json > ${FILE}.S.uniq.fas
         
         ```
   
 </br>

4.  And, lastly, you will use the program `raxml-ng` to obtain the tree: 

      ```bash
      threads=auto
      raxml-ng --redo --threads $threads --msa ${FILE}.S.uniq.fas --tree pars{5} --model GTR+G+I
      cp ${FILE}.S.uniq.fas.raxml.bestTree ${FILE}.S.uniq.tree
      ```
      > Remember to update the variable 'threads'  according to your resources

---

Once you have the tree, you are ready to run a selection analysis with different methods implemented in the software hyhpy. For this practice, you will run [BUSTED](https://academic.oup.com/mbe/article-lookup/doi/10.1093/molbev/msv035), [FEL](https://academic.oup.com/mbe/article/22/5/1208/1066893), [MEME](https://journals.plos.org/plosgenetics/article?id=10.1371/journal.pgen.1002764) and [BGM](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.0030231) analyses:</br>

   + The first method is **BUSTED** (**B**ranch-Site **U**nrestricted **S**tatistical **T**est for **E**pisodic **D**iversification). By applying this method, you are asking whether the S-gene has experienced **positive selection at at least one site on at least one branch (gene-wide level, not site-specific - evidence ratios are not statistically robust)** of the tree (=one BA.1 genome):

      ```bash
      hyphy busted CPU=0 --alignment ${FILE}.S.uniq.fas --tree ${FILE}.S.uniq.tree --branches Internal --rates 3 --starting-points 5
      ```
            
      > Setting CPU=0 in HyPhy tells the program to use all available processor cores, speeding up analyses by running calculations in parallel.
   
   + When applying **FEL** (**F**ixed **E**ffects **L**ikelihood) to your data, you obtain the ML estimate of non-synoymous (dN) and synonymous (dS) substitution rates in each codon site (amino acid position) for the entire Spike CDS alignment acroos the phylogeny. Therefore, you are assuming **constant selection pressures along the entire history of BA.1 sequences**:
   
      ```bash
     hyphy fel CPU=0 --alignment ${FILE}.S.uniq.fas  --tree ${FILE}.S.uniq.tree --branches Internal  --ci Yes
      
      ```
   
   + Whith **MEME** (**M**ixed **E**ffects **M**odel of **E**volution) you will identify episodes of **positive selection** in the S-gene affecting a **small subset of branches at individual sites**. In other words, episodic positive or diversifying selection:
   
      ```bash
      hyphy meme CPU=0 --alignment ${FILE}.S.uniq.fas  --tree ${FILE}.S.uniq.tree --branches Internal
      
      ```
     
   + Finally, the **BGM** (**B**ayesian **G**raphical **M**odel) method is a tool for detecting correlated amino acid substitutions in the Spike protein of Omicron BA.1. This correlation should be suggestive of **coevolutionary interactions between amino acid positions** in this protein:
     
      ```bash
      hyphy bgm CPU=0 --alignment ${FILE}.S.uniq.fas --tree ${FILE}.S.uniq.tree --branches Internal --min-subs 2 --steps 1000000 --burn-in 100000
      
      ```
     
***

To visualize json results use [hyphy-vision tool](http://vision.hyphy.org/)    
Remember that you can retrieve the result files from the container by moving or copying all output files into the shared folder (for more details about how to share this folder, see the instructions provided [here](https://www.ub.edu/molevol/Docencia/CG-MGG/docker-instructions-MGG.html)). 

***

<p><strong>Doubts?</strong></p>

Contact:    

Edmund R.R. Moody: edmund_moody(at)ub.edu   

Alejandro Sánchez: elsanchez(at)ub.edu 




