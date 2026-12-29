# dengue--comparative-genomics 
Comparative genomic and phylogenetic analysis of Dengue Virus Type 2 (DENV-2) using Python, Biopython, multiple sequence alignment, and genetic distance analysis.
## Dataset
Twenty publicly available DENV-2 genome sequences were collected from NCBI. After quality control, 11 genomes with no ambiguous bases or duplicate sequences were retained for analysis. The retained genomes originated from Dhaka, Bangladesh, and were collected between July and August 2023.
## Methods
 Retrieved DENV-2 genome sequences from NCBI in FASTA format.
 Performed sequence quality control and filtered ambiguous and duplicate sequences.
 Calculated nucleotide composition and GC content using Biopython.
 Performed multiple sequence alignment using MAFFT.
 Calculated pairwise genetic distances and visualized them as a heatmap.
 Constructed a Neighbor-Joining phylogenetic tree to explore genetic relationships.
 Exported the results, visualizations, and metadata for interpretation.
## How to Run
 Download or clone this repository.
 Open `denv2-comparative-genomics-analysis.ipynb` in Google Colab.
 Install the required tools: Biopython, Pandas, NumPy, Matplotlib, Seaborn, and MAFFT.
 Run the notebook cells in order, ensuring the input FASTA files and file paths are available.
 Review the generated results and figures.
 ## Repository Structure

- `data/raw/` — Original DENV-2 genome sequences.
- `data/processed/` — Cleaned and aligned genome sequences.
- `results/` — Quality control, metadata, genetic distances, and phylogenetic tree data.
- `figures/` — GC content graph, distance heatmap, and phylogenetic tree image.
- `denv2-comparative-genomics-analysis.ipynb` — Complete analysis notebook.
## Results
11 of 20 DENV-2 genomes passed quality control.
Each retained genome was 10,723 nucleotides long.
GC content ranged from 45.78% to 45.90%.
55 pairwise genetic distances were calculated, with a mean distance of 0.00265.
The Neighbor-Joining tree showed close genetic relationships among most isolates, with one comparatively divergent isolate.
These findings describe the selected Dhaka isolates and should not be generalized to global DENV-2 diversity.
## Visualizations

### GC Content
![GC Content](figures/gc_content.png)

### Genetic Distance Heatmap
![Genetic Distance Heatmap](figures/distance_heatmap.png)

### Phylogenetic Tree
![Phylogenetic Tree](figures/phylogenetic_tree.png)
## Limitations

- The analysis includes only 11 quality-filtered genomes from Dhaka, Bangladesh.
- The samples cover a limited collection period (July–August 2023).
- The Neighbor-Joining tree is exploratory and does not include bootstrap support.
- The results cannot establish direct transmission or represent global DENV-2 diversity.

## References

- [NCBI Nucleotide Database](https://www.ncbi.nlm.nih.gov/nuccore/)
- [Biopython](https://biopython.org/)
- [MAFFT Multiple Sequence Alignment](https://mafft.cbrc.jp/alignment/software/)
- [Google Colab](https://colab.research.google.com/)
