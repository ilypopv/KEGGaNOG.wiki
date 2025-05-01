
# `Heatmap` FUNCTION

This API generates a heatmap from `KEGGaNOG` output, with optional grouping.<br>
If user is not happy with default `KEGGaNOG`'s heatmap — user can adjust some parameters!<br>
For now the main usability for `heatmap()` function is:
- Setting difficult sample name in `KEGGaNOG`'s `single` mode
- Reordering samples on heatmap in `KEGGaNOG`'s `multi` mode
- Using different figure size in any mode<br>

`heatmap()` function automatically understands if input data frame is single sample or multi sample

> `Heatmap API` is under development — more features coming soon

```
heatmap(df, ...)
```

### PARAMETERS

| PARAMETER | DESCRIPTION |
|-----------|-------------|
| `df` | Input data as a pandas DataFrame<br>**TYPE**: `pd.DataFrame` |
| `figsize` | Size of the heatmap figure (width, height)<br>**TYPE**: `Tuple[int, int]`<br>**DEFAULT**: `(10, 10)` |
| `color` | Colormap name<br>**TYPE**: `str`<br>**DEFAULT**: `"YlGnBu"` |
| `group` | Enable grouped heatmap layout<br>**TYPE**: `bool`<br>**DEFAULT**: `False` |
| `sample_name` | Name of a single sample to create per-sample heatmap (used in `single` mode only)<br>**TYPE**: `str or None`<br>**DEFAULT**: `None` |
| `annot` | Annotate cells with values (used in `single` mode only)<br>**TYPE**: `bool`<br>**DEFAULT**: `False` |

---

### RETURNS

Returns an object with:  
- `fig`: the Matplotlib figure object  
- `ax`: the Matplotlib axis object  

The object includes `.plotfig()` and `.savefig()` methods for convenience.

---

## USAGE EXAMPLE

### `Single` MODE

First, run `KEGGaNOG` in single-sample mode:

> Where to get demo data? [Here](https://github.com/iliapopov17/KEGGaNOG/wiki)

```
! KEGGaNOG -i demo_data/LaPla/LaPla.emapper.annotations -o KEGGaNOG_single_output
```

Then generate a full heatmap of pathway completeness<br>
Now we can set the sample name comprehensively — using regular expressions 

```python
import kegganog as kgn
import pandas as pd

df = pd.read_csv("KEGGaNOG_single_output/SAMPLE_pathways.tsv", sep="\t")

kgnheat = kgn.heatmap(df, color="Greens", annot=False, sample_name="$\it{Lpb. plantarum}$ IS-10506")

# Show the figure
kgnheat.plotfig()
```

**Sample output**:

<img src="https://github.com/user-attachments/assets/ec684e58-ed9a-4896-a18d-2903b2e1ca62" alt="heatmap_figure" width="600"/>

For saving a plot please use:

```
kgnheat.savefig("pic_name.png", dpi=600)
```

### `Multi` MODE

First, run `KEGGaNOG` in multi-sample mode:

> Where to get demo data? [Here](https://github.com/iliapopov17/KEGGaNOG/wiki)

```
! KEGGaNOG -M -i demo_data/listFile.txt -o KEGGaNOG_multi_output
```

Then generate a full heatmap of pathway completeness<br>
`kgn.heatmap()` takes exactly the same order of samples as they are in input data frame<br>
To change the order of samples on heatmap please change the order of columns in df


```python
import kegganog as kgn
import pandas as pd

df = pd.read_csv("KEGGaNOG_multi_output/merged_pathways.tsv", sep="\t")
df = df[["Function", "StaCa", "BaSu", "TheMa", "PsePu", "AciSa", "MeRu", "CloAce", "LaPla", "SoCe", "BaThe"]]

kgnheat = kgn.heatmap(
    df,
    color="Greens",
    group=False,
)

# Show the figure
kgnheat.plotfig()
```

**Sample output**:

<img src="https://github.com/user-attachments/assets/34386078-4408-4b6e-bc43-6fa3fe10afa1" alt="heatmap_figure" width="600"/>

For saving a plot please use:

```
kgnheat.savefig("pic_name.png", dpi=600)
```