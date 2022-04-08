# Pipeline with commands

Step by step process of the lab



Canu:

## Quast:

`#! /bin/bash -l`

`#SBATCH -A uppmax2022-2-5`

`#SBATCH -M snowy`

`#SBATCH -p core`

`#SBATCH -n 4`

`#SBATCH -t 13:00:00`

`#SBATCH -J quast_felix`

`#SBATCH --mail-type=ALL`

`#SBATCH --mail-user felix.wae@gmail.com`



`# Load modules`

`module load bioinfo-tools`

`module load quast`



`# Commands`

`quast.py -R /home/fewa6597/genome_analysis/Genome_Analysis_VT22/data/raw_data/reference/OBMB01.fasta \`

 `/home/fewa6597/genome_analysis/Genome_Analysis_VT22/results/canu/assembled_genome.contigs.fasta \`




Trimmomatic:


