### Available subcommands

```Bash
USAGE:
    segul <SUBCOMMAND>

FLAGS:
    -h, --help       Prints help information
    -V, --version    Prints version information

SUBCOMMANDS:
    concat     Concatenates alignments
    convert    Converts sequence formats
    filter     Filter alignments with specified min taxon completeness, alignment length, or parsimony informative sites
    help       Prints this message or the help of the given subcommand(s)
    id         Gets sample ids from multiple alignments
    summary    Gets alignment summary stats
```

### Input options

- Option `-i` or `--input`: Use for a single file input. Only available for convert and summary subcommands.
- Option `-d` or `--dir`: If your input is a path to a directory. The directory input requires users to specify the input format. Available for all subcommands.
- Option `w` or `--wildcard`: If your input is wilcards. This is more flexible than the other two input options and can accept multiple values. Available for all subcommands.

### Input format

Arguments: `-f` or `--input-format`

Availabilities: all subcommands

It is used to specify the input format. For a sinlge input `-i` or `--input` and `-w` or `--wildcard`, this is not required.

Input format options (all in lowercase):

- `auto` (default)
- `nexus`
- `phylip`
- `fasta`

### Output

Arguments: `-o` or `--output`

Availabilities: all subcommands

For a single output task, such as converting a single file, or concatenating alignment, the output will be the file name for the output. For a multiple output task, such as converting multiple files to a different format, the output will be the directory name for the output. The app will use the input file name for each output file.

The app by default write to the current working directory.

### Output format

Arguments: `-F` or `--output-format`

Availabilities: all subcommands

By default the output format is `nexus`. Use this option to specify the output format. Below is the available output formats.

Sequential formats:

- `nexus`
- `phylip`
- `fasta`

Interleaved formats:

- `fasta-int`
- `nexus-int`
- `phylip-int`

### Data types

Argument: `--datatype`

Availabilities: all subcommands

The app support both DNA and amino acid sequences. By default the data type is set for DNA sequences. If your input file is amino acid sequences, you will need to change the data type to `aa`. By specifying the data type, the app will check if your sequence files contain valid IUPAC characters. Except for computing summary statistics, you can set data type to `ignore` to skip checking the IUPAC characters. It usually speeds up the computation for about 40%. Use this option when you are sure your sequences contain only IUPAC characters.

To summarize, available data types:

- `aa`
- `dna`
- `ignore`

### Special options

#### Partition format

Arguments: `-p` or `--part`

Availabilities: concat and filter subcommands

This option is used to specify the partition format. By default the format is nexus. Available options:

- `charset` (embedded in a nexus sequence)
- `nexus`
- `raxml`

#### Percentage interval

Arguments: `-i` or `--interval`

Availability: summary subcommand

This option is to specify the percentage decrement interval for computing data matrix completeness in summary statistics. Available interval: `1`, `2`, `5`, `10`.

#### Filtering options

Only available for the filter subcommand. Available options:

- `-l` or `--len`: To filter alignments based on minimal alignment length
- `--percent`: To filter based on percentage of data matrix completeness.
- `--npercent`: The same as `--percent`, but accept multiple values. This option allows you to create collections of alignments with different data matrix completeness in a single command.
- `--pinf`: To filter based on the number of parsimony informative sites.
- `--ntax`: To defined the total number of taxa. By default the app determines the number of taxa in all the alignments based on the numbers of unique IDs.

### Special flags

- `--codon`: Use to set the partition format to codon model. Available in the concat and filter subcommands (if you choose to concatenate the result).

- `--concat`: Available for the filter subcommand. If is set, the app will concatenate filtered alignments in lieu to copying the files.

- `--sort`: Available for the convert subcommand to sort the sequences based on their IDs in alphabetical order.

- `-h` or `--help`: To display help information.

- `--version`: To display the app version information.