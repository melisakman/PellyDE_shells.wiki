This wiki gives an outline of how The Pelargonium RNA-seq data composed of 4 species, 3 treatments (no water, low water, regular water) and 2 timepoints (1 early and 1 late response) were analyzed.

# 1. Quality control:

Fastqc was used for quality control of both the raw and trimmed reads. The script is called:

FastQC_raw.sh

fastqc /home/makman/Rawdata/Pellies_NYU/1_NoIndex_L007_R1_001.fastq.gz
fastqc /home/makman/Rawdata/Pellies_NYU/1_NoIndex_L007_R2_001.fastq.gz
fastqc /home/makman/Rawdata/Pellies_NYU/ma_1_NoIndex_L001_R1_001.fastq.gz
fastqc /home/makman/Rawdata/Pellies_NYU/ma_1_NoIndex_L001_R2_001.fastq.gz

#2. Demultiplexing:

This was done with sabre. The script:

Demultiplex_sabre_beforetrim.sh

sabre pe -m 1 -c -f /home/makman/Rawdata/Pellies_NYU/combined_forward.fastq -r /home/makman/Rawdata/Pellies_NYU/combined_reverse.fastq -b /home/makman/Pellies/Demultiplexed/sabre_barcodes.txt -u unknown_barcode1.fastq -w unknown_barcode2.fastq

#3. Trimming was done with trimmomatic. Scripts:

demultiplex_trimmomatic_Pellies1-9.sh

java -jar ./trimmomatic-0.33.jar PE -threads 64 /home/makman/Pellies/Demultiplexed/notrim/Pelly10_F.fastq /home/makman/Pellies/Demultiplexed/notrim/Pelly10_R.fastq /home/makman/Pellies/Demultiplexed/notrim/Pelly10_F_trimmed_paired.fastq /home/makman/Pellies/Demultiplexed/notrim/Pelly10_F_trimmed_unpaired.fastq /home/makman/Pellies/Demultiplexed/notrim/Pelly10_R_trimmed_paired.fastq /home/makman/Pellies/Demultiplexed/notrim/Pelly10_R_trimmed_unpaired.fastq ILLUMINACLIP:adapters.fa:2:30:10 LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:36 

#4. Mapping to the reference was done with bowtie and eXpress combination. Scripts for index and mapping:

