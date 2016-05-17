# THE MINER AND miniMINER ALGORITHMS

MINER is algorithm to identify protein functional sites from an input multiple sequence alignment, especially ligand-binding and active site regions. The algorithm windows an input alignment, and then compares the phylogenetic similarity of each window to the original alignment using a modified partition metric algorithm. A phylogenetic similarity score (PSZ) quantifies how similar each window is to the alignment; more negative scores indicate greater similarity. All overlapping windows scoring past a PSZ threshold, which can be automatically determined, are grouped into a phylogenetic motif (PM). An online webMINER implementation of the algorithm is available, which also includes a number of data visualization tools.

For high-throughput applications, we have developed miniMINER. Unlike the original algorithm described above, miniMINER does not actually identify PMs. Meaning, it does not group overlapping windows scoring past the PSZ threshold into a single PM. Rather, miniMINER simply outputs a PSZ score for each window of an input alignment. After miniMINER is complete, the user can define a PSZ threshold and group into PMs manually. Alternately, the full range of thresholds using a receiver operating characteristic or similar statistic can be analyzed. To do so, the user must map the output from window-space to alignment position-space. We have found that the most accurate and simple way to do this to assign each alignment position the PSZ score for the window centered on it; as such, window width should be an odd number. The only problem with this approach is that the extreme N- and C-terminal ends of the alignment are not considered, but this is generally acceptable as they are rarely associated with ligand-binding and/or active site regions. In addition, miniMINER has all of the NJ tree-building functionality of ClustalW, so it can also be used to as a simple tree-building tool.


# References
 
1.	La D, Sutch B, Livesay DR (2005). Predicting protein functional sites with phylogenetic motifs. Proteins, 58:309-320.
2.	Roshan U, Livesay DR, La D (2005). Improved phylogenetic motif identification using parsimony. Fifth IEEE Symposium on Bioinformatics and Bioengineering, BIBE05:19-26.
3.	KC DB, Livesay DR. Topology improves phylogenetic motif functional site predictions. IEEE/ACM Transactions on Computational Biology and Bioinformatics, In press.
4.	La D, Livesay DR (2005). Accurate functional site prediction using an automated algorithm suitable for heterogeneous datasets. BMC Bioinformatics, 6:116.
5.	La D, Livesay DR (2005). MINER: software for phylogenetic motif identification. Nucleic Acids Research, 33:W267-W270. webMINER can be accessed at: http://coit-apple01.uncc.edu/MINER.
6.	See: http://en.wikipedia.org/wiki/Receiver_operating_characteristic.
7.	KC DB, Livesay DR (2008). Improving position specific predictions of protein functional sites using phylogenetic motifs. Bioinformatics, 24:2308-2316.
8.	Saitou N, Nei M (1987). The neighbor-joining method: a new method for reconstructing phylogenetic trees. Molecular Biology and Evolution, 4:406-425.
9.	Chenna R, Sugawara H, Koike T, et al. (2003). Multiple sequence alignment with the Clustal series of programs. Nucleic Acids Research, 31:3497-3500.
