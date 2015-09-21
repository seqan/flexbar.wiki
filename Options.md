## Program options
Usage of Flexbar version 2.4 on command-line:

        flexbar -r reads [-t target] [-b barcodes] [-a adapters] [options]

Information on software:

        -h, --help
              Displays this help message.
            --version
              Display version information
        -w, --advanced
              Print advanced options help screen.
        -i, --cite
              Show program reference for citation.

### Basic parameters
Input of read files, specification of their format and further main options:

        -n, --threads NUM
              Number of threads to employ. Default: 1.
        -t, --target STR
              Prefix for output file names or paths. Default: flexbar.
        -r, --reads FILE
              Fasta/q file or stdin (-) with reads that may contain barcodes.
        -p, --reads2 FILE
              Second input file of paired reads, gz and bz2 files supported.
        -f, --format STR
              Quality format: sanger, solexa, i1.3, i1.5, i1.8 (illumina 1.8+).
        -c, --color-space
              Input in color-space format csfasta or csfastq in sanger scaling.

### Barcode detection
Barcodes are detected, removed and guide the separation of reads:

        -b,  --barcodes FILE
               Fasta file with barcodes for demultiplexing that may contain N.
        -br, --barcode-reads FILE
               Fasta/q file composed of separate barcode reads for detection.
        -be, --barcode-trim-end STR
               Type of detection, see section trim-end modes. Default: ANY.
        -bn, --barcode-tail-length NUM
               Region size in tail trim-end modes. Default: barcode length.
        -bo, --barcode-min-overlap NUM
               Minimum overlap of barcode and read. Default: barcode length.
        -bt, --barcode-threshold NUM
               Allowed mismatches and gaps per 10 bases overlap. Default: 1.0.
        -bk, --barcode-keep
               Keep barcodes within reads instead of removal.
        -bu, --barcode-unassigned
               Include unassigned reads in output generation.
        -bm, --barcode-match NUM
               Alignment match score. Default: 1.
        -bi, --barcode-mismatch NUM
               Alignment mismatch score. Default: -1.
        -bg, --barcode-gap NUM
               Alignment gap score. Default: -9.

### Adapter removal
Adapter sequences are detected and removed if criteria are met:

        -a,  --adapters FILE
               Fasta file with adapters for removal that may contain N.
        -as, --adapter-seq STR
               Single adapter sequence as alternative to adapters option.
        -ae, --adapter-trim-end STR
               Type of removal, see section trim-end modes. Default: RIGHT.
        -an, --adapter-tail-length NUM
               Region size for tail trim-end modes. Default: adapter length.
        -ad, --adapter-read-set STR
               Restriction to single read set in paired mode. One of 1 and 2.
        -ao, --adapter-min-overlap NUM
               Minimum overlap of adapter and read sequence. Default: 1.
        -at, --adapter-threshold NUM
               Allowed mismatches and gaps per 10 bases overlap. Default: 3.0.
        -am, --adapter-match NUM
               Alignment match score. Default: 1.
        -ai, --adapter-mismatch NUM
               Alignment mismatch score. Default: -1.
        -ag, --adapter-gap NUM
               Alignment gap score. Default: -7.

### Filtering and trimming
You can filter and trim reads before and after processing barcodes and adapters:

        -u, --max-uncalled NUM
              Allowed uncalled bases (N or .) for each read. Default: 0.
        -x, --pre-trim-left NUM
              Trim given number of bases on 5' read end before detection.
        -y, --pre-trim-right NUM
              Trim specified number of bases on 3' end prior to detection.
        -q, --pre-trim-phred NUM
              Trim 3' end until specified or higher quality reached.
        -k, --post-trim-length NUM
              Trim to specified read length from 3' end after removal.
        -m, --min-read-length NUM
              Minimum read length to remain after removal. Default: 18.

### Output selection
Select options for output file generation:

        -o, --fasta-output
              Prefer non-quality formats fasta and csfasta for output.
        -z, --zip-output STR
              Enable direct compression of output files. One of GZ and BZ2.
        -1, --stdout-reads
              Write reads to stdout instead of files if not being paired.
        -j, --length-dist
              Generate length distribution for read output files.
        -s, --single-reads
              Write single paired reads for too short counterparts.

### Logging and tagging
Invoke Flexbar with --log-level ALL to print alignments or choose to tag modified reads:

        -l, --log-level STR
              Print valid optimal read alignment. One of ALL, MOD, and TAB.
        -g, --removal-tags
              Tag reads that are subject to adapter or barcode removal.
        -e, --number-tags
              Replace read tags by ascending number to save space.
        -d, --random-tags
              Random read tags at barcode or adapter positions with N.
