**Before diving into the exercises, please read the [General Guidelines](https://github.com/RomainFeron/workshop-snakemake-sibdays2020/wiki/Exercises%3A-General-guidelines/)**

***

### Exercise 1

**Context**

We will start by aligning reads to the reference assembly using the BWA mem algorithm, which is arguably the standard aligner for short reads.

**Task**

Implement a rule to align reads to the already indexed assembly using [BWA](http://bio-bwa.sourceforge.net/).

**Details**

* The reference assembly file is `data/genome.fa`
* For now, your rule should only align the existing reads file: `data/samples/A.fastq`
* The command to align reads to an indexed assembly with BWA is: `bwa mem <assembly_file> <reads_file>`
* BWA mem outputs alignments in the SAM format; usually, it is advised to use the BAM format (a compressed binary version of SAM). SAM files can be converted to BAM with the software [Samtools](http://www.htslib.org/doc/samtools.html); in this case, we can pipe the output of BWA to samtools to obtain a BAM file with the following command: `bwa mem <assembly_file> <reads_file> | samtools view -b > <output_file>`. By default, the results of `samtools view` are output to `stdout`, we need to redirect it to the actual output file with `>`
* The output file will have the extension `.bam` (don't forget to specify this in the output directive!).

**Relevant Wiki section**

[Defining rules](https://github.com/RomainFeron/workshop-snakemake-sibdays2020/wiki/Defining-rules)

***

### Exercise 2

**Context**

We have implemented a rule to align reads to a reference, but this rule only works for the reads file `data/samples/A.fastq`. We would like to align another reads file `data/samples/B.fastq`, and maybe even more reads files in the future.

**Task**

Generalize the alignment rule to handle any reads file present in `data`. From now on, rules should always be written to handle any relevant input from previous rules.

**Relevant Wiki section**

[Wildcards](https://github.com/RomainFeron/workshop-snakemake-sibdays2020/wiki/Wildcards)


**Hint**

<details>
  <summary>Click to expand</summary>
  <br/>Use a wildcard to specify the reads file name.
  <br/>Don't forget the output file extension: '.bam'
</details>

***

### Exercise 3

**Context**

We aligned the reads to the reference and generated BAM files. Many analyses require that BAM files are sorted by genomic coordinates, because sorted BAM files can be processed much more easily than unsorted ones.

**Task**

Implement a rule to sort the BAM files with [Samtools](http://www.htslib.org/doc/samtools.html).

**Details**

* The command to sort BAM files with Samtools is `samtools sort -O bam <alignment_file> > <output_file>`
* The **-O** parameter specify the output format. By default, the results are output to `stdout`, which we redirect to the output file with `>`. 
* The output file will have the extension `.sorted.bam` (to differentiate them from the alignment bam files).

***

### Exercise 4

**Context**

Just like we did with the reference assembly, it is common to index alignment files to speed up access to specific regions in the alignment.

**Task**

Implement a rule to index the sorted BAM files with [Samtools](http://www.htslib.org/doc/samtools.html).

**Details**

* The command to index BAM files with Samtools is `samtools index <alignment_file>`
* For this rule, you don't have to specify the output file in the command, as it will be automatically generated. You'll still need to specify the output in the `output` directive! The index file will have the extension `.bam.bai`.

***

### Exercise 5

**Context**

We aligned reads from two samples (**A** and **B**) to the reference assembly, and obtained two sorted and indexed alignment files. We will now call variants from these two files together; the output will be a [VCF](https://en.wikipedia.org/wiki/Variant_Call_Format) file.

**Task**

Implement a rule to call genomic variants from the alignment files using [BCFtools](https://samtools.github.io/bcftools/bcftools.html).

**Details**
* The command to generate the VCF file is: `bcftools mpileup -f <assembly_file> <alignment_files> | bcftools call -mv - > <output_file>`
* Variant calling processes all alignment files together; use concepts from this section to do that. Your rule should also make sure that the alignment files are indexed
* The **-v** flag in bcftools call is used to output only variant sites. The **-m** flags specify to use a specific variant calling model (multiallelic and rare variants caller)
* The output file will have the extension `.vcf`

**Relevant Wiki section**

[The expand syntax](https://github.com/RomainFeron/workshop-snakemake-sibdays2020/wiki/The-'expand'-syntax)

**Hints**

<details>
  <summary>Process all alignment files</summary>
  <br/> - Use the expand syntax to collect all alignment files.
  <br/> - Add a list of samples to your Snakefile for convenience.
</details>

<details>
  <summary>Ensure alignment files are indexed</summary>
  <br/>Add the output of the indexing rule as input to the variant calling rule.
</details>


***

### Exercise 6

**Context**

BCF tools calls variants using a probabilistic model. An important parameter of this model is the expected substitution rate. We would like to add a parameter to the variant calling rule to easily specify this substitution rate.

**Task**

Add a non-file parameter to the variant calling rule to control prior substitution rate.

**Details**

* The prior substitution rate is given to `bcftools call` with the parameter **-P**.
* The default value is *0.001*

**Relevant Wiki section**

[Non-file rule parameters](https://github.com/RomainFeron/workshop-snakemake-sibdays2020/wiki/Non-file-rule-parameters)


***

### Exercise 7

**Context**

We now have a VCF file containing all variants for our samples. We would now like to quantify each type of substitution (*e.g.* A->T, C->A, ...) to detect potential biases. 

We provide the external script `create_substitution_table.py` at the root of the `workflow` folder. 

**_If you are ahead, you can have fun writing the Python script yourself._** 

This script should parse the output of the variant calling rule and output a table of substitution counts for each combination of nucleotides. If you decide to implement the script yourself:

* Only consider SNPs, *i.e.* single nucleotide substitutions, ignore insertions and deletions
* A suggestion of final output would be a tabulated file (tsv) containing a matrix with the following structure:

|   | A | T | G | C |
|---|---|---|---|---|
| A | - | x | x | x |
| T | x | - | x | x |
| G | x | x | - | x |
| C | x | x | x | - |

**Task**

Implement a rule to quantify SNP substitutions from the VCF file generated by the variant calling rule.

**Details**

* Call the external Python script `create_substitution_table.py` from the rule using the `script` directive. 

**Relevant Wiki section**

[Executing Python code](https://github.com/RomainFeron/workshop-snakemake-sibdays2020/wiki/Executing-Python-code)


**Hints**

<details>
  <summary>Parsing of VCF file</summary>
  <br/> VCF files are complex and not entirely standardized. Fortunately, for this exercise, we only need very little information that is easily accessible: the reference nucleotide and the variant nucleotide.
The first lines of the file are comments, starting with "##". You can skip these lines when parsing the file.
Then, there is a header line starting with a single "#", that you can skip as well (you could skip all lines starting with "#").
<br/> Then, for each line in the file, we want to split the line with the separator TAB ("\t"); the reference allele will be in the 3rd field and the variant allele will be in the 4th field (0-based indexing).
<br/> To save the results while processing the file, you could store the counts for each substitution in a dictionary, or even a Defaultdict if you know how to use them.
</details>


***

### Exercise 8

**Context**

We have a basic implementation of our entire workflow. We have seen how to run Snakemake to generate a given target, and in this case we would run `snakemake <output_of_substitution_count_rule>`. We would like to be able to automatically generate the final output when calling `snakemake` without arguments.

**Task**

Implement a special rule so that the final output is generated by default when running `snakemake` without specifying a target.

**Hints**

<details>
  <summary>Special rules</summary>
  <br/>Remember how the default target is selected if not specified in command line (see the  <a href="https://github.com/RomainFeron/workshop-snakemake-sibdays2020/wiki/Executing-Workflows">Executing Workflows</a>  section). Also, keep in mind that a rule is not required to have an output!
</details>

<details>
  <summary>Structure of the special rule</summary>
  <br/>You can define a rule at the top of the Snakefile that will take as input the final output that you want to generate (from the last rule you wrote). This rule should not have any output or any shell command, only an input directive.
</details>

***

### Exercise 9

**Context**

We have now implemented all the steps of our pipeline. We would like to visualize the process with Snakemake's built-in DAG visualization feature.

**Task**

Visualize the entire workflow’s Directed Acyclic Graph.

**Details**

* Save the results as a PNG or SVG picture.
* Specify the right targets to visualize the entire workflow!

**Relevant Wiki section**

[Executing workflows](https://github.com/RomainFeron/workshop-snakemake-sibdays2020/wiki/Executing-Workflows)

**Hint**

<details>
  <summary>Command</summary>
  <br/> Command: snakemake <targets> --dag | dot -Tpng > dag.png
</details>

<details>
  <summary>Targets</summary>
  <br/> To visualize the entire workflow, you need to specify the results of the substitution count rule.
</details>

***

### Exercise 10

**Context**

Several rules from our workflow have several parameters. We should make our workflow easily customizable by defining these parameters in a config file.

**Task**

Add a config file to specify parameter values for the workflow, and use it in the workflow's definition.

**Details**

* Try to identify the parameters that can be defined in the config file; there are at least three that are listed in the hint below
* Modify the rules to make use of the config file
* Remember that the content of the config file is stored in a dictionary named `config`

**Relevant Wiki section**

[Config files](https://github.com/RomainFeron/workshop-snakemake-sibdays2020/wiki/Config-files)

**Hints**

<details>
  <summary>Parameters to implement</summary>
  <br/> - Assembly file path
  <br/> - Number of threads for BWA mem
  <br/> - Prior mutation rate for bcftools call
</details>

***

### Exercise 11

**Context**

Let's make our workflow easier to debug with some logs!

**Task**

Add a log directive to the alignment rule and the variant calling rule.

**Relevant Wiki section**

[Threads, log, and benchmark](https://github.com/RomainFeron/workshop-snakemake-sibdays2020/wiki/Advanced-directives:-threads,-log,-and-benchmark)

***

### Exercise 12

**Context**

At the moment, samples are defined in a list at the top of the Snakefile (implemented in the first question of the previous [exercises series](Exercises-series-1). To further improve our workflow's usability, we would like to define samples in the config file, so they can easily be added, removed, or modified by the user.

**Task**

Implement a parameter in the config file to specify samples and associated read files.

**Details**

* Add samples as named parameters in the config file; think about how to specify the path to read files
* Modify the variant calling rule to use sample names from the config file
* Modify the alignment rule to get the path to the reads file for a sample from the config file
* Add the sample `C` to the list of samples (reads file path: `data/samples/C.fastq`)

**Relevant Wiki section**

[Config files](https://github.com/RomainFeron/workshop-snakemake-sibdays2020/wiki/Config-files)

**Hints**

<details>
  <summary>Implementing samples in the config file</summary>
  <br/>There are several ways we could implement this parameter. Here, we recommend adding samples as named parameters with the path to the reads file as value: "<sample>: <path/to/reads/file.fastq>"
</details>

<details>
  <summary>Get reads file for a sample from the config file</summary>
  <br/>For this, you will have to use an input function which returns the path to the reads file from the sample name, which is contained in the value of the wildcard "sample"
</details>

***

### Exercise 13

**Context**

To make our workflow reproducible, we will make use of the Conda integration feature of Snakemake, so that users do not need to manually manage software dependencies. **Note: the first execution of the workflow after adding Conda environments will take some time, because Conda will have to install all the software**.

**Task**

Update the workflow to make use of Conda environments. You can decide how to organize these environments (single environment for the entire workflow, one environment per rule, ...).

**Details**

* Create one or several conda environment files for your workflow
* The tools to include in the environment are `bwa` (version 0.7.17), `samtools` (version 1.9), and `bcftools` (version 1.9)
* Add a conda directive to all rules that use these tools

**Relevant Wiki section**

[Automatic software deployment with Conda](https://github.com/RomainFeron/workshop-snakemake-sibdays2020/wiki/Automatic-software-deployment-with-Conda)

***

### Bonus exercise 1

**Context**

Although our workflow does not implement many rules, we can break it down in modules so that maintaining and extending the workflow is easier in the future. 

**Task**

Break down the workflow in modules in a way that makes sense to you.

**Details**

* Think of the best way to group rules in modules
* Update the Snakefile to use your new modules

**Hints**

<details>
  <summary>Suggested organization</summary>
  <br/>You could group together rules related to alignment and handling of BAM files in one snakefile, and rules related to variant calling and post-processing in another snakefile.
</details>

**Relevant Wiki section**

[Modularization: snakefiles and subworkflows](https://github.com/RomainFeron/workshop-snakemake-sibdays2020/wiki/Modularization:-snakefiles-and-subworkflows)

***

### Bonus exercise 2

**Context**

After adding conda environments, we now have all the files that will be in the final version of our workflow. It's a good time to organize the directory according to the official guidelines.

**Task**

Organize the workflow directory to follow the official guidelines.

**Details**

* Implement the proper directory structure
* Name and organize files according to the guidelines; add comments if you would like

**Relevant Wiki section**

[Workflow organization: guidelines and good practices](https://github.com/RomainFeron/workshop-snakemake-sibdays2020/wiki/Workflow-organization:-guidelines-and-good-practices)

***

### Bonus exercise 3

**Context**

This is it, the workflow is now complete ! All that's left to do is to create an archive for redistribution.

**Task**

Create an archive of your workflow using Snakemake's built-in functionality

**Relevant Wiki section**

[Workflow organization: guidelines and good practices](https://github.com/RomainFeron/workshop-snakemake-sibdays2020/wiki/Workflow-organization:-guidelines-and-good-practices)

***

**If you followed the workshop to this point, you’ll have a good example of Snakemake workflow that you can use as reference to build your own workflows. Hopefully, you are now familiar with the proper practices to organize, implement, and run a solid Snakemake workflow. There are several additional advanced concepts, and we cannot cover them all. In the next section, we will present the ones we thought are the most important most users.**

**If you are seriously interested in using Snakemake in your own work, it is advised to read the entire documentation once to learn about all the features of Snakemake.**

**Finally, feel free to contact us with any questions about Snakemake. Although we are not official experts and we may not be able to answer your question, we have been using it for some time and we may save you a day or two of head scratching, just because we encountered the exact same problem as you and spent a day scratching our own head ;)**
