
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


# Alternate Usage

    java -jar miniminer-1.2.0.jar -m -t10 Sample.seq


* `-m`	Creates the PM score file for trees, trees are built in memory.
* `-t10`	Columns with more than (not equal to) 10% gaps are ignored.

The output is the same three files as above.


    java -jar miniminer-1.2.0.jar -a -s -t0 -w10 Sample.seq


* `-a`	Outputs all of the NJ trees in the current directory.
* `-s`	Outputs all the alignment window (.seq) files in a test folder.
* `-t0`	Columns with even a single gap are ignored.
* `-w10`	Window width is 10 alignment positions.

This option generates 315 files of three types:
Sample.seq.xxx.nj – NJ tree for alignment window xxx (there are 157 of these…one for each window).
Sample.seq.xxx.seq – FASTA file for alignment window xxx (there are also 157 of these).
Sample.seq.masked – The actual ‘masked’ alignment file that was considered by miniMINER.


    java -jar miniminer-1.2.0.jar -n Sample.seq


* `-n`	Creates the NJ tree files in a test folder, but nothing else is done. Meaning, in this application miniMINER is simply used as a NJ tree-building program.

This option generates only one output file, Sample.seq.nj, which is the NJ tree constructed on the whole alignment input.



