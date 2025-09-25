# `Streamgraph` FUNCTION

This API provides a function to create a streamgraph from `KEGGaNOG` multi-sample output. It visualizes completeness values of pathway groups across multiple samples using a flowing stacked area plot.

---

### PARAMETERS

| PARAMETER | DESCRIPTION |
|-----------|-------------|
| `df` | Input data as a pandas DataFrame <br>**TYPE**: `pd.DataFrame` |
| `figsize` | Size of the figure (width, height)<br>**TYPE**: `Tuple[int, int]`<br>**DEFAULT**: `(14, 7)` |
| `bar_width` | Width parameter for sample<br>**TYPE**: `float`<br>**DEFAULT**: `0.6` |
| `cmap` | Colormap name (e.g. `"tab20"`) or list of HEX colors for groups<br>**TYPE**: `str or List[str]`<br>**DEFAULT**: `"tab20"` |
| `fill_alpha` | Transparency of the filled area<br>**TYPE**: `float`<br>**DEFAULT**: `1.0` |
| `edgecolor` | Outline color for each stacked area (group layer)<br>**TYPE**: `str or None`<br>**DEFAULT**: `None` |
| `edge_linewidth` | Width of group layer outlines<br>**TYPE**: `float`<br>**DEFAULT**: `0.3` |
| `title` | Plot title<br>**TYPE**: `str or None`<br>**DEFAULT**: `None` |
| `title_fontsize` | Font size of the title<br>**TYPE**: `float`<br>**DEFAULT**: `16.0` |
| `title_color` | Font color of the title<br>**TYPE**: `str`<br>**DEFAULT**: `"black"` |
| `title_weight` | Font weight of the title<br>**TYPE**: `str`<br>**DEFAULT**: `"normal"` |
| `title_style` | Font style of the title<br>**TYPE**: `str`<br>**DEFAULT**: `"normal"` |
| `xlabel` | Label for the x-axis<br>**TYPE**: `str`<br>**DEFAULT**: `"Samples"` |
| `xlabel_fontsize` | Font size for x-axis label<br>**TYPE**: `float`<br>**DEFAULT**: `12.0` |
| `xlabel_color` | Font color of x-axis label<br>**TYPE**: `str`<br>**DEFAULT**: `"black"` |
| `xlabel_weight` | Font weight of x-axis label<br>**TYPE**: `str`<br>**DEFAULT**: `"normal"` |
| `xlabel_style` | Font style of x-axis label<br>**TYPE**: `str`<br>**DEFAULT**: `"normal"` |
| `ylabel` | Label for the y-axis<br>**TYPE**: `str`<br>**DEFAULT**: `"Total Completeness"` |
| `ylabel_fontsize` | Font size for y-axis label<br>**TYPE**: `float`<br>**DEFAULT**: `12.0` |
| `ylabel_color` | Font color of y-axis label<br>**TYPE**: `str`<br>**DEFAULT**: `"black"` |
| `ylabel_weight` | Font weight of y-axis label<br>**TYPE**: `str`<br>**DEFAULT**: `"normal"` |
| `ylabel_style` | Font style of y-axis label<br>**TYPE**: `str`<br>**DEFAULT**: `"normal"` |
| `xticks_rotation` | Rotation angle of x-axis tick labels<br>**TYPE**: `float`<br>**DEFAULT**: `45.0` |
| `xticks_ha` | Horizontal alignment of x-axis tick labels<br>**TYPE**: `str`<br>**DEFAULT**: `"center"` |
| `xticks_fontsize` | Font size of x-axis tick labels<br>**TYPE**: `float`<br>**DEFAULT**: `12.0` |
| `xticks_color` | Font color of x-axis tick labels<br>**TYPE**: `str`<br>**DEFAULT**: `"black"` |
| `xticks_weight` | Font weight of x-axis tick labels<br>**TYPE**: `str`<br>**DEFAULT**: `"normal"` |
| `xticks_style` | Font style of x-axis tick labels<br>**TYPE**: `str`<br>**DEFAULT**: `"normal"` |
| `grid` | Whether to show grid lines<br>**TYPE**: `bool`<br>**DEFAULT**: `True` |
| `grid_linestyle` | Grid line style (e.g. `"--"`)<br>**TYPE**: `str`<br>**DEFAULT**: `"--"` |
| `grid_alpha` | Transparency of grid lines<br>**TYPE**: `float`<br>**DEFAULT**: `0.7` |
| `legend_fontsize` | Font size of legend labels<br>**TYPE**: `float`<br>**DEFAULT**: `9.0` |
| `legend_loc` | Legend position keyword <br>**TYPE**: `str`<br>**DEFAULT**: `"upper left"` |
| `legend_bbox` | Manual legend box anchor <br>**TYPE**: `Tuple[float, float]`<br>**DEFAULT**: `(1.05, 1)` |
| `show_legend` | Whether to display legend<br>**TYPE**: `bool`<br>**DEFAULT**: `True` |
| `background_color` | Background color of the figure<br>**TYPE**: `str or None`<br>**DEFAULT**: `None` |

---

### RETURNS

Returns an object with:  
- `fig`: the Matplotlib figure  
- `ax`: the Matplotlib axis  

The object includes `.plotfig()` and `.savefig()` methods for visualization or export.

---

## USAGE EXAMPLE

First, run `KEGGaNOG` in multi-sample mode:

> Where to get demo data? [Here](https://github.com/iliapopov17/KEGGaNOG/wiki)

```
! KEGGaNOG -M -i demo_data/listFile.txt -o KEGGaNOG_multi_output
```

Then you can visualize pathway group completeness across samples:

```python
import kegganog as kgn
import pandas as pd

df = pd.read_csv("KEGGaNOG_multi_output/merged_pathways.tsv", sep="\t")

kgnstream = kgn.streamgraph(
    df,
    figsize=(14, 7),
    cmap="tab20",
    xlabel="Samples",
    ylabel="Completeness",
    edgecolor="black",
    grid=True
    )

# Show the figure
kgnstream.plotfig()
```

**Sample output**:

![kgnstream_OLD](https://github.com/user-attachments/assets/e82654fc-478a-4233-8478-f2c69ee4a1a6)

To save the plot:

```python
kgnstream.savefig("pic_name.png", dpi=600)
```