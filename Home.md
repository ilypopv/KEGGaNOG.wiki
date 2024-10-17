# KEGGaNOG Usage Guide

## Installation

```bash
conda create -n kegganog python=3.6
conda activate kegganog
pip install kegganog
```

## Usage Guide

As the demo data for this usage guide `eggNOG-mapper` output of *Lpb. plantarum* IS-10506 is used<br>
It is a probiotic from [I am better than I look: genome based safety assessment of the probiotic Lactiplantibacillus plantarum IS-10506](https://bmcgenomics.biomedcentral.com/articles/10.1186/s12864-023-09495-y) study

First, we download the data

**_Input_**

```
wget https://raw.githubusercontent.com/iliapopov17/KEGGaNOG/refs/heads/main/demo_data/out.emapper.annotations
```

### First run

Then we run `KEGGaNOG`

**_Input_**

```
KEGGaNOG --i out.emapper.annotations --o output
```

By the key `--i` user must provide the input (`eggNOG-mapper` output file)
By the key `--o` user must provide the path to output directory (it will be created if it does not exist)

The resulted figure:

<img src='https://github.com/iliapopov17/KEGGaNOG/blob/main/demo_data/fisrt_demo.png' width="100%">

### Second run

We can adjust the dpi of the resulted heatmap by using `--dpi` key<br>
300 dpi is used by default

**_Input_**

```
KEGGaNOG --i out.emapper.annotations --o output --dpi 600
```

The resulted figure:

<img src='https://github.com/iliapopov17/KEGGaNOG/blob/main/demo_data/second_demo.png' width="100%">

### Third run

We can adjust the sample name by using `--n` key<br>
It supports regular expressions, so to make some words in italics (like this: *Lpb. plantarum* IS-10506) please use `$\it{Lpb. plantarum}$ IS-10506`<br>
'SAMPLE' is the default sample name

**_Input_**

```
KEGGaNOG --i out.emapper.annotations --o output --dpi 600 --n '$\it{Lpb. plantarum}$ IS-10506'
```

The resulted figure:

<img src='https://github.com/iliapopov17/KEGGaNOG/blob/main/demo_data/final_demo.png' width="100%">