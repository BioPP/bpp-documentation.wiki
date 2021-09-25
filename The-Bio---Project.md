The aim of the Bio++ Project is to provide re-usable code for the rapid
development of robust applications in the fields of sequence analysis,
phylogenetics, molecular evolution and population genetics.

Bio++ is designed in an extensible object-oriented way, in the C++ language.

== Available methods ==

=== Sequence analysis ===

* Sequence and Site objects, with various Alphabet support (DNA, RNA, Proteins, Codons, any 'Word' of a given size).
* Several containers available for inner storage, with several implementations. Support for alignments.
* Various I/O formats supported: Fasta, Mase, Clustal, Phylip, DCSE, GenBank (sequence only), etc.
* Sequence manipulation: truncation, concatenation, sub-sequences, etc.
* <i>In silico</i> molecular biology: (reverse) transcription, translation, replication.
* Several genetic codes availables: Standard and mitochondrial (vertebrates, echinoderms, yeast and other invertabrates)
* Amino acids properties: volume, polarity and charge + physico-chemical distance (Miyata and Grantham) + import from any AAIndex entry.
* Consensus sequences.
* Pairwise alignment.
* Similarity score computation.
* Sequence bootstrap.
* Homogeneity test (Bowker's test).
* NGS tools: sequence quality scores, file formats (Phred, FastQ, MAF, etc).
* etc.

=== Phylogenetics and molecular evolution ===

<h4>Data structure and IO</h4>
<ul>
  <li>Phylogenetic trees.</li>
  <li>IO from newick files, with support for multiple entries.</li>
  <li>Support for NHX and Nexus formats.</li>
</ul>

<h4>Phylogenetic reconstuction methods</h4>
<ul>
  <li>Parsimony (NNI)</li>
  <li>Distance matrices estimation and I/O to files in Phylip format.</li>
  <li>Distance methods: (U/W)PGMA, NJ, BioNJ.</li>
  <li>Maximum likelihood (NNI, including a PhyML-like algorithm).</li>
  <li>Mixed distance/ML tree reconstruction (iterative approaches).</li>
  <li>Tree consensus methods, bipartitions, bootstrap value computations.</li>
</ul>

<h4>Substitution models</h4>
<ul>
  <li>JC, K80, T92, F84, HKY85, TN93, GTR and more for nucleotides,</li>
  <li>JC, DSO78, JTT92 + any PAML-formated model description for proteins, with possibility to estimate equilibrium frequencies.</li>
  <li>Various codon models: Muse &amp; Gaut 1994, Yang &amp; Nielsen 1998, Goldman &amp; Yang 1994 + user-defined.</li>
  <li>Support for rate-across sites models, with virtually any probability distribution, allowing for invariant classes.</li>
  <li>Covarion models.</li>
  <li>Model including gaps.</li>
  <li>Global clock tree likelihood models.</li>
  <li>Virtually any kind of non-homogeneous model is supported!</li>
  <li>Mixed models, including PAML's M1, M2, M3, M7 and M8.</li>
</ul>

<h4>Molecular evolution tools</h4>
<ul>
  <li>Parameter estimation under maximum likelihood.</li>
  <li>Ancestral states reconstructions: Marginal likelihood.</li>
  <li>(Weighted) substitution mapping.</li>
  <li>Sequences simulation under any substitution model, homogeneous or not.</li>
</ul>

<h3>Population genetics</h3>

<ul>
<li>A new file format to deal with codominant markers and bio-sequence data for individuals.</li>
<li>Import and export methods with various population genetics software.</li>
<li>Specific containers for polymorphism data.</li>
<li>Diversity and polymorphism statistics for codominant and sequence data.</li>
<li>Estimation of Wright F-statistics and pairwise genetic distance on codominant markers.</li>
<li>Statistics on synonymous and non synonymous sites for coding sequences</li>
<li>Various 'Neutrality' statistics on sequence data (Tajima, Fu and Li, Rand and Kann ...).</li>
<li>Various measures of linkage disequilibrium.</li>
<li>etc.</li>
</ul>


<h3>Genomics tools</h3>

<ul>
<li>Efficient parser for read sequences with quality scores (FastQ).</li>
<li>Efficient customizable parse for genome alignments in MAF format.</li>
<li>Classes and tools for handling features (GFF and GTF).</li>
<li>etc.</li>
</ul>


<h3>Numerical calculus</h3>

<ul>
<li>Numerical tools: extended functions (log, factorial, etc.)</li>
<li>Vector tools: element-wise functions, statistics (mean, var, sd, correlation, information theory)</li>
<li>Classes for matrices implementation.</li>
<li>Linear algebra: eigen decomposition, LU decomposition, inversion, etc.</li>
<li>Random number generation: Quick &amp; Dirty (32bits only), Wichmann and Hill, Knuth. Samplers from probability distributions (uniform, normal, gamma, etc.).</li>
<li>Function object implementation, with first and second order derivatives.</li>
<li>Numerical derivatives computation.</li>
<li>Optimization algorithms: Golden section search, Brent's algorithm, Powell's and Downhill simplex method, but also methods using derivatives like conjugate gradient and Newton's method.
Object implementation of these methods, using the event-driven Optmizer interface (works with Function objects).</li>
<li>Statistics: DataTable object, with I/O from CSV files, probability distributions, sampling and simulations.</li>
<li>Kernel density methods.</li>
<li>etc.</li>
</ul>

<h3>Utils</h3>

<ul>
<li>Files: working on file paths, getting file extensions and names, testing existence, open and store in string arrays, etc.</li>
<li>Text: convert text to any other type and vice versa, remove spaces, tokenize, switch between upper/lower case, etc.</li>
<li>Applications: read options from a file or command line</li>
<li>etc.</li>
</ul>

<h3>Graphical components for GUI development</h3>

<p>These classes are developped using the Qt library.</p>

<ul>
<li>Tree canvass and controlers</li>
</ul>

<p>The PhyView phylogenetic editor is the first program to use the library. It features several methods like tree edition, rerooting, branch length editing, subtree sampling, and allows to associate data to a tree [[File:PhyView_0.1.0.png|center|thumb|400px|PhyView]].</p>
