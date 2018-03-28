This wiki provides details about using buildClassifier.py script.

### **Required Dependencies**
`Python 3.x` and following python modules:  
* `subprocess  `  
* `multiprocessing  ` 
* `logging`
* `Matplotlib `   
* `datetime`
* `time`
* `timeit`
* `argparse`
* `PyPDF2`
* `random`

### **Script Parameters**
1. `PATH  to the INPUT FOLDER`- Folder containing sequence file(s) in Tag_count format with “tag” preceding “count”; no blank lines separating sequences are permitted. Tag should be separated from count by only 1 TAB.    

1. `PATH to the GENOME INDEX`- Bowtie index for the plant/animal of interest 
1. `miRNA file`-  Sequences must be in FASTA format with the ">name" proceeding each sequence; no blank lines separating sequences are permitted. Only A, U, C, G, T are allowed. Keep the name of the sequences short to retain optimal quality of the figures. For example, instead of ">osa-miR523f MIMAT0023516 Oryza sativa" as a name for a sequence in the FASTA file, use ">osa-miR818f" 
1. `PATH to the OUTPUT FOLDER`- Output folder for results
 

### **Running the script**
`python3.4  ["PATH  to the INPUT FOLDER"] ["PATH to the GENOME INDEX"] [miRNA file] ["PATH to the OUTPUT FOLDER"] `

* Example Usage `python3.4  Tailing_Pipeline_v13.py  "/Tailing /Input " "/GenomeIndex/MAIZE_AGPv2_genome"  miRNA.fa  "/Tailing /Output"`

### **Output File**
* **Results Folder**
   1.  merged_full.pdf — a single pdf with all images  
   1.  individual pdfs
   1.  text files stores tailing and truncation information (i.e. tail patterns and their lengths)

***

### **NOTE**

* Ideally, I would create a Tailing folder and put the script and miRNA file in there. Then, I would copy all tag count files inside the Tailing folder.    
* Next, I would create an input folder inside the Tailing folder (Tailing/Input) and copy the tag count files there too. 
* Next, I would create an output folder under Tailing folder (Tailing/Output). Output folder is where you'll have all your results.    
