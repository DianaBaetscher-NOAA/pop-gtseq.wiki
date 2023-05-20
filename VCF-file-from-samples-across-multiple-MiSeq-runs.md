18 May 2023

### Process

1. Sample numbers must be unique (often, GTseq runs all start with sample number s1, e.g.).
 This requires renaming the sam file header (not the actual file name!) and remaking the bam files for the VCF with these new headers.

The code to do this is in the /scripts directory: ```rename_sams.sh```

Do this for the two more recent MiSeq runs:

POP_gtseq_fullrun1 (now starts at s288 and ends at pop s863)

POP_gtseq_fullrun2 (now starts at s864 and ends at s1247)

Script = ```rename_sam_files.sh``` run from within the ```POP/gtseq/date_pop/*map directory```

2. Re-run the bam files and indexed bam files with the renamed sam files (from the ```POP/gtseq directory```). Script = ```processing_renamed_sams.sh```

3. Make a new VCF file for each run from the main directory (```POP/gtseq```). Script = ```generate_vcf.sh```

4. Merge VCF files

Check out some space/time:
```{sh eval=FALSE}
srun -c 2 -t 03:00:00 --pty /bin/bash
```

On Sedna, I need to load some modules:
   module load bio/bcftools/1.11
   module load lib64/htslib/1.11

1. Next, zip the vcf files:
``` bgzip file.vcf```

2. Then sort with bcftools:
```(base) [dbaetscher@node36 20230425_pop]$ bcftools sort -O z --output-file pop1.vcf.gz POP_gtseq_fullrun1_renamed_filtered.vcf.gz```

3. Then index:
```(base) [dbaetscher@node36 20230425_pop]$ bcftools index pop1.vcf.gz```

4. Finally, merge:
```bcftools merge -Oz POPMix.vcf.gz POP_gtseq3_filtered.vcf.gz > POPmerged.vcf.gz```

5. Now, to run microhaplot, I need to bgunzip the merged vcf file:
```(base) [dbaetscher@node36 gtseq]$ gunzip pop_four_runs_merged.vcf.gz```

NOTE: the "renamed_map" directory only contains the bam files (not the sam files)



