
# `Radarplot` FUNCTION

This API provides a function to create a radar plot from `KEGGaNOG` multi-sample output. It visualizes completeness values of selected pathways across multiple samples in a circular (radial) format.

```
radarplot(df, pathways, ...)
```

### PARAMETERS

| PARAMETER | DESCRIPTION |
|-----------|-------------|
| `df` | Input data as a pandas DataFrame<br>**TYPE**: `pd.DataFrame` |
| `pathways` | List of pathway names to include in the radar plot<br>**TYPE**: `List[str]` |
| `figsize` | Size of the figure (width, height)<br>**TYPE**: `Tuple[int, int]`<br>**DEFAULT**: `(8, 8)` |
| `colors` | List of colors for the samples<br>**TYPE**: `List[str] or None`<br>**DEFAULT**: `None` |
| `sample_order` | Custom order of sample names<br>**TYPE**: `List[str] or None`<br>**DEFAULT**: `None` |
| `title` | Plot title<br>**TYPE**: `str or None`<br>**DEFAULT**: `None` |
| `title_fontsize` | Font size of title<br>**TYPE**: `float`<br>**DEFAULT**: `14.0` |
| `title_color` | Font color of title<br>**TYPE**: `str`<br>**DEFAULT**: `"black"` |
| `title_weight` | Font weight of title<br>**TYPE**: `str`<br>**DEFAULT**: `"normal"` |
| `title_style` | Font style of title<br>**TYPE**: `str`<br>**DEFAULT**: `"normal"` |
| `title_y` | Vertical alignment of the title<br>**TYPE**: `float`<br>**DEFAULT**: `1.1` |
| `label_fontsize` | Font size of axis labels (pathways)<br>**TYPE**: `float`<br>**DEFAULT**: `10.0` |
| `label_color` | Font color of axis labels<br>**TYPE**: `str`<br>**DEFAULT**: `"black"` |
| `label_weight` | Font weight of axis labels<br>**TYPE**: `str`<br>**DEFAULT**: `"normal"` |
| `label_style` | Font style of axis labels<br>**TYPE**: `str`<br>**DEFAULT**: `"normal"` |
| `label_background` | Background color of axis labels<br>**TYPE**: `str or None`<br>**DEFAULT**: `None` |
| `label_edgecolor` | Edge color of axis label boxes<br>**TYPE**: `str or None`<br>**DEFAULT**: `None` |
| `label_pad` | Padding for labels<br>**TYPE**: `float`<br>**DEFAULT**: `1.05` |
| `ytick_fontsize` | Font size of radial axis ticks<br>**TYPE**: `float`<br>**DEFAULT**: `8.0` |
| `ytick_color` | Font color of radial axis ticks<br>**TYPE**: `str`<br>**DEFAULT**: `"black"` |
| `ytick_weight` | Font weight of radial axis ticks<br>**TYPE**: `str`<br>**DEFAULT**: `"normal"` |
| `ytick_alpha` | Alpha (opacity) of radial ticks<br>**TYPE**: `float`<br>**DEFAULT**: `0.5` |
| `yticklabels` | Custom labels for radial axis ticks<br>**TYPE**: `List[str] or None`<br>**DEFAULT**: `None` |
| `fill_alpha` | Transparency of the filled area<br>**TYPE**: `float`<br>**DEFAULT**: `0.2` |
| `line_width` | Line width of radar plot borders<br>**TYPE**: `float`<br>**DEFAULT**: `2.0` |
| `line_style` | Line style<br>**TYPE**: `str`<br>**DEFAULT**: `"-"` |
| `legend_loc` | Legend position keyword<br>**TYPE**: `str`<br>**DEFAULT**: `"upper right"` |
| `legend_bbox` | Manual legend box anchor<br>**TYPE**: `Tuple[float, float] or None`<br>**DEFAULT**: `None` |
| `show_legend` | Whether to display legend<br>**TYPE**: `bool`<br>**DEFAULT**: `True` |
| `background_color` | Background color of the figure<br>**TYPE**: `str or None`<br>**DEFAULT**: `None` |

---

### RETURNS

Returns an object with:  
- `fig`: the Matplotlib figure object  
- `ax`: the Matplotlib axis object  

The object includes `.plotfig()` and `.savefig()` methods for convenience.

---

## USAGE EXAMPLE

First, run `KEGGaNOG` in multi-sample mode:

> Where to get demo data? [Here](https://github.com/iliapopov17/KEGGaNOG/wiki)

```
! KEGGaNOG -M -i demo_data/listFile.txt -o KEGGaNOG_multi_output
```

Then you can build a radar plot of selected pathways across samples:

```python
import kegganog as kgn
import pandas as pd

df = pd.read_csv("KEGGaNOG_multi_output/merged_pathways.tsv", sep="\t")

# List of pathways to visualize
pathways = ["Glycolysis", "Chemotaxis", "Cobalamin biosynthesis"]
# Order of samples on radar plot
sample_order = ["SoCe", "PsePu", "CloAce", "BaSu", "MeRu", "AciSa", "StaCa", "LaPla", "BaThe", "TheMa"]


kgnradar = kgn.radarplot(
    df,
    pathways=pathways,
    sample_order=sample_order,
    label_weight="bold",
    label_background="white",
    label_edgecolor="black",
    label_pad=1.15,
    colors=["#1f77b4", "#2ca02c", "#ff7f0e"],
    yticklabels=["0.2", "", "0.6", "", "1.0"],
    fill_alpha=0.15
)

# Show the figure
kgnradar.plotfig()
```

**Sample output**:

![image](https://github.com/user-attachments/assets/dd75e5d8-e3c8-4eaa-b009-02c042534a53)

To save the plot:

```python
kgnradar.savefig("pic_name.png", dpi=600)
```
