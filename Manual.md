# THE MINER AND miniMINER ALGORITHMS

MINER is algorithm to identify protein functional sites from an input multiple sequence alignment, especially ligand-binding and active site regions. The algorithm windows an input alignment, and then compares the phylogenetic similarity of each window to the original alignment using a modified partition metric algorithm. A phylogenetic similarity score (PSZ) quantifies how similar each window is to the alignment; more negative scores indicate greater similarity. All overlapping windows scoring past a PSZ threshold, which can be automatically determined, are grouped into a phylogenetic motif (PM). An online webMINER implementation of the algorithm is available, which also includes a number of data visualization tools.

For high-throughput applications, we have developed miniMINER. Unlike the original algorithm described above, miniMINER does not actually identify PMs. Meaning, it does not group overlapping windows scoring past the PSZ threshold into a single PM. Rather, miniMINER simply outputs a PSZ score for each window of an input alignment. After miniMINER is complete, the user can define a PSZ threshold and group into PMs manually. Alternately, the full range of thresholds using a receiver operating characteristic or similar statistic can be analyzed. To do so, the user must map the output from window-space to alignment position-space. We have found that the most accurate and simple way to do this to assign each alignment position the PSZ score for the window centered on it; as such, window width should be an odd number. The only problem with this approach is that the extreme N- and C-terminal ends of the alignment are not considered, but this is generally acceptable as they are rarely associated with ligand-binding and/or active site regions. In addition, miniMINER has all of the NJ tree-building functionality of ClustalW, so it can also be used to as a simple tree-building tool.


# Java

For machines running Windows, Solaris or LINUX: In order for miniMINER to work, you must have Java Development Kit (JDK) 6 installed on your computer. JDK 6 (Java version 1.6.x) is likely already installed on your computer, but if not, can be downloaded from: http://www.java.com/en/download/index.jsp. 

For Mac’s: If you have OS X Snow Leopard (10.6) running on your machine, miniMINER should run fine. If you are running OS X Leopard (10.5) or earlier, your machine will likely default to Java version 1.5.x, leading to the error message shown. Never fear, Java 1.6 is likely already installed on your computer. The default path to Java version 1.6 is:
    /System/Library/Frameworks/JavaVM.framework/Versions/1.6/Commands/java
If version 1.6 is not installed on your machine, you must install it. The above link for Windows, Solaris and LINUX machines will not work for updating Mac’s because Apple supplies its own version of Java via the Software Update functionality (within the Apple menu). If your Mac software updates are current, version 1.6 should be installed. But if not, you download it manually from Apple at the URL below. Yet, you will still have to explicitly include the above path to use it. We recommend making a simple alias in your .bashrc file to avoid having to type the full path each time.
[http://support.apple.com/kb/DL972](http://support.apple.com/kb/DL972)

If you are working on a large dataset and experiencing OutOfMemoryError, you can expand the amount of memory assigned to Java Virtual Machine using –Xmx switch. For instance, you should include –Xmx1024M right after -jar to make java use 1GB of memory then your Java command will look like:

    java -jar -Xmx1024M  miniminer-1.2.0.jar [arguments]


# Usage

The miniMINER software is a console application that will work on any operating system with Java SE 6 installed. We have included a number of usage options within miniMINER, which allows the user to use it to calculate PSZ scores or to construct neighbor joining (NJ) phylogenetic trees. The command line syntax to run miniMINER is: 

    java -jar miniminer-1.2.0.jar (-m|-n|-a) [-tX] [-wX] [-k] [-s] inputfile

The input file must be in FASTA format. The software functions in the following modes: 

* -m	Normal usage, which calculates and outputs the PSZ scores. Trees are temporarily built in memory, but are not output.
* -n	Construct and output the NJ tree for the input alignment (does not calculate PSZ scores).
* -a	Construct and output the NJ trees for each alignment window (does not calculate PSZ scores).

The `-t` option defines an acceptable gap threshold. Any column with a gap percentage higher than the specified integer is ignored, meaning they are treated as if they do not exist. The default `-t` threshold is 50%, which is what we normally suggest. 

The `-w` option defines the window width. If not explicitly stated, the default width is 5. 

The `-k` option uses the Kimura substitution model in construction of the NJ trees (used ONLY in conjunction with the `-n` or `-a` options). This option should only be used when using miniMINER to construct NJ trees from an alignment of nucleic acid sequences. WARNING: MINER does not do a very good job of predicting functional regions within nucleic acid data.

The -s option is used to output windowed alignment files (used in conjunction with the -a option).


# An Example

A sample input file, Sample.seq, is included within this distribution of miniMINER. The sample input includes 70 triosephosphate isomerase sequences. The alignment has a length of 306 positions, 166 of which are without gaps. The default usage for the files provided in this distribution, would be:

    java -jar miniminer-1.2.0.jar -m -t Sample.seq

* `-m` 	Creates the PM score file for trees, trees are built in memory. 
* `-t`	Columns with more than 50% (default) gaps are ignored.

The output of which will be three files:
* _Sample.seq.scores.z.txt_ – A 2-column text file providing PSZ vs. window number output.
* _Sample.seq.scores.txt_ – A 2-column text file providing the raw partition metric scores vs. window number output.
* _Sample.seq.masked_ – The actual ‘masked’ alignment file that was considered by miniMINER. Note that the number of windows in the above two files is `m – (w-1)`, where `m` is the masked alignment length and `w` is the window width.
