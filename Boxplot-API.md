# `Boxplot` FUNCTION

This API provides a function to create a customizable boxplot from `KEGGaNOG` `multi` mode output, typically used to visualize pathway completeness across multiple samples.

It includes features for styling axes, grid lines, background color, and boxplot outlier visibility.

```
boxplot(df, ...)
```

### PARAMETERS

| PARAMETER | DESCRIPTION |
|-----------|-------------|
| `df` | Input data as a pandas DataFrame<br>**TYPE**: `pd.DataFrame` |
| `figsize` | Size of the figure (width, height)<br>**TYPE**: `Tuple[int, int]`<br>**DEFAULT**: `(12, 6)` |
| `color` | Box color<br>**TYPE**: `str or None`<br>**DEFAULT**: `"blue"` |
| `showfliers` | Whether to show outlier points<br>**TYPE**: `bool`<br>**DEFAULT**: `True` |
| `title` | Plot title<br>**TYPE**: `str or None`<br>**DEFAULT**: `None` |
| `title_fontsize` | Font size of title<br>**TYPE**: `float`<br>**DEFAULT**: `16.0` |
| `title_color` | Font color of title<br>**TYPE**: `str`<br>**DEFAULT**: `"black"` |
| `title_weight` | Font weight of title<br>**TYPE**: `str`<br>**DEFAULT**: `"normal"` |
| `title_style` | Font style of title<br>**TYPE**: `str`<br>**DEFAULT**: `"normal"` |
| `xlabel` | Label for X-axis<br>**TYPE**: `str`<br>**DEFAULT**: `"Samples"` |
| `xlabel_fontsize` | Font size of X-axis label<br>**TYPE**: `float`<br>**DEFAULT**: `14.0` |
| `xlabel_color` | Font color of X-axis label<br>**TYPE**: `str`<br>**DEFAULT**: `"black"` |
| `xlabel_weight` | Font weight of X-axis label<br>**TYPE**: `str`<br>**DEFAULT**: `"normal"` |
| `xlabel_style` | Font style of X-axis label<br>**TYPE**: `str`<br>**DEFAULT**: `"normal"` |
| `ylabel` | Label for Y-axis<br>**TYPE**: `str`<br>**DEFAULT**: `"Completeness Value"` |
| `ylabel_fontsize` | Font size of Y-axis label<br>**TYPE**: `float`<br>**DEFAULT**: `14.0` |
| `ylabel_color` | Font color of Y-axis label<br>**TYPE**: `str`<br>**DEFAULT**: `"black"` |
| `ylabel_weight` | Font weight of Y-axis label<br>**TYPE**: `str`<br>**DEFAULT**: `"normal"` |
| `ylabel_style` | Font style of Y-axis label<br>**TYPE**: `str`<br>**DEFAULT**: `"normal"` |
| `xticks_rotation` | Rotation angle for X-axis tick labels<br>**TYPE**: `float`<br>**DEFAULT**: `45.0` |
| `xticks_ha` | Horizontal alignment of X-axis ticks<br>**TYPE**: `str`<br>**DEFAULT**: `"center"` |
| `xticks_fontsize` | Font size of X-axis ticks<br>**TYPE**: `float`<br>**DEFAULT**: `12.0` |
| `xticks_color` | Font color of X-axis ticks<br>**TYPE**: `str`<br>**DEFAULT**: `"black"` |
| `xticks_weight` | Font weight of X-axis ticks<br>**TYPE**: `str`<br>**DEFAULT**: `"normal"` |
| `xticks_style` | Font style of X-axis ticks<br>**TYPE**: `str`<br>**DEFAULT**: `"normal"` |
| `yticks_fontsize` | Font size of Y-axis ticks<br>**TYPE**: `float`<br>**DEFAULT**: `12.0` |
| `yticks_color` | Font color of Y-axis ticks<br>**TYPE**: `str`<br>**DEFAULT**: `"black"` |
| `yticks_weight` | Font weight of Y-axis ticks<br>**TYPE**: `str`<br>**DEFAULT**: `"normal"` |
| `yticks_style` | Font style of Y-axis ticks<br>**TYPE**: `str`<br>**DEFAULT**: `"normal"` |
| `grid` | Display grid<br>**TYPE**: `bool`<br>**DEFAULT**: `True` |
| `grid_color` | Color of grid lines<br>**TYPE**: `str`<br>**DEFAULT**: `"grey"` |
| `grid_linestyle` | Style of grid lines<br>**TYPE**: `str`<br>**DEFAULT**: `"--"` |
| `grid_linewidth` | Width of grid lines<br>**TYPE**: `float`<br>**DEFAULT**: `0.5` |
| `background_color` | Background color of the figure<br>**TYPE**: `str or None`<br>**DEFAULT**: `None` |

### RETURNS

Returns an object with:  
- `fig`: the Matplotlib figure object  
- `ax`: the Matplotlib axis object  

The object includes `.plotfig()` and `.savefig()` methods for convenience.

## USAGE EXAMPLE

First, run `KEGGaNOG` in multi-sample mode

> Where to get demo data? [Here](https://github.com/iliapopov17/KEGGaNOG/wiki)

```
! KEGGaNOG -M -i demo_data/listFile.txt -o KEGGaNOG_multi_output
```

Then You can easily build a `boxplot` on `KEGGaNOG` output

```python
import kegganog as kgn
import pandas as pd

df = pd.read_csv("KEGGaNOG_multi_output/merged_pathways.tsv", sep="\t")

kgnbox = kgn.boxplot(
    df,
    color="#90ee90",
    title="", title_fontsize = 12, title_weight = "normal",
    xticks_rotation = 0,
    ylabel="Pathways completeness value", ylabel_fontsize = 12, ylabel_weight = "normal",
    figsize=(10, 6),
)

# To plot a fig please use:
kgnbox.plotfig()
```

**Sample output**:

![image](https://github.com/user-attachments/assets/f98fd993-20b7-4b00-b203-83b40fe35f9c)

`kgn.boxplot()` returns an object containing the boxplot figure and axis, so, user is able to further customize its plot!<br>
E.g. the user wants to visually highlight a completeness threshold of 0.3 across samples:

```python
kgnbox.ax.axhline(0.3, color="red", linestyle="--", linewidth=1.5)

kgnbox.plotfig()
```

**Sample output**:

![image](https://github.com/user-attachments/assets/9354b8ec-9ddf-43a5-875b-dc1b20c3186b)

For saving a plot please use:

```python
kgnbox.savefig("pic_name.png", dpi=600)
```