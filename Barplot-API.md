# `Barplot` FUNCTION

This API provides a function to create a customizable horizontal barplot from `KEGGaNOG` `single` mode output, typically used to visualize pathways completeness — it only takes pathways with completeness > 0.

`barplot(df, ...)`

## PARAMETERS

|PARAMETER|DESCRIPTION|
|---------|-----------|
|`df` | Input data as a pandas DataFrame<br>**TYPE**: `pd.DataFrame`|
|`figsize` | Size of the figure (width, height)<br>**TYPE**: `Tuple[int, int]`<br>**DEFAULT**: `(8, 12)`
|`cmap` | Colormap name or list of colors<br>**TYPE**: `str or list`<br>**DEFAULT**: `"Greens"`
|`cmap_range` | Colormap index range<br>**TYPE**: `Tuple[int, int]`<br>**DEFAULT**: `(8, 30)`
|`title` | Plot title<br>**TYPE**: `str or None`<br>**DEFAULT**: `None`
|`title_fontsize` | Font size of title<br>**TYPE**: `float`<br>**DEFAULT**: `16.0`
|`title_color` | Font color of title<br>**TYPE**: `str`<br>**DEFAULT**: `"black"`
|`title_weight` | Font weight of title<br>**TYPE**: `str`<br>**DEFAULT**: `"normal"`
|`title_style` | Font style of title<br>**TYPE**: `str`<br>**DEFAULT**: `"normal"`
|`xlabel` | Label for X-axis<br>**TYPE**: `str`<br>**DEFAULT**: `"Pathway completeness"`
|`xlabel_fontsize` | Font size of X-axis label<br>**TYPE**: `float`<br>**DEFAULT**: `14.0`
|`xlabel_color` | Font color of X-axis label<br>**TYPE**: `str`<br>**DEFAULT**: `"black"`
|`xlabel_weight` | Font weight of X-axis label<br>**TYPE**: `str`<br>**DEFAULT**: `"normal"`
|`xlabel_style` | Font style of X-axis label<br>**TYPE**: `str`<br>**DEFAULT**: `"normal"`
|`ylabel` | Label for Y-axis<br>**TYPE**: `str`<br>**DEFAULT**: `"Pathway"`
|`ylabel_fontsize` | Font size of Y-axis label<br>**TYPE**: `float`<br>**DEFAULT**: `14.0`
|`ylabel_color` | Font color of Y-axis label<br>**TYPE**: `str`<br>**DEFAULT**: `"black"`
|`ylabel_weight` | Font weight of Y-axis label<br>**TYPE**: `str`<br>**DEFAULT**: `"normal"`
|`ylabel_style` | Font style of Y-axis label<br>**TYPE**: `str`<br>**DEFAULT**: `"normal"`
|`xticks_fontsize` | Font size of X-axis ticks<br>**TYPE**: `float`<br>**DEFAULT**: `12.0`
|`xticks_color` | Font color of X-axis ticks<br>**TYPE**: `str`<br>**DEFAULT**: `"black"`
|`xticks_weight` | Font weight of X-axis ticks<br>**TYPE**: `str`<br>**DEFAULT**: `"normal"`
|`xticks_style` | Font style of X-axis ticks<br>**TYPE**: `str`<br>**DEFAULT**: `"normal"`
|`yticks_fontsize` | Font size of Y-axis ticks<br>**TYPE**: `float`<br>**DEFAULT**: `12.0`
|`yticks_color` | Font color of Y-axis ticks<br>**TYPE**: `str`<br>**DEFAULT**: `"black"`
|`yticks_weight` | Font weight of Y-axis ticks<br>**TYPE**: `str`<br>**DEFAULT**: `"normal"`
|`yticks_style` | Font style of Y-axis ticks<br>**TYPE**: `str`<br>**DEFAULT**: `"normal"`
|`grid` | Display grid<br>**TYPE**: `bool`<br>**DEFAULT**: `True`
|`grid_linestyle` | Line style of grid lines<br>**TYPE**: `str`<br>**DEFAULT**: "--"
|`grid_alpha` | Opacity of grid lines<br>**TYPE**: `float`<br>**DEFAULT**: 0.5
|`background_color` | Background color of the figure<br>**TYPE**: `str or None`<br>**DEFAULT**: None
|`sort_order` | Sort bars by value ("ascending" or "descending")<br>**TYPE**: `str or None`<br>**DEFAULT**: None

### RETURNS

Returns an object with:
- `fig`: the Matplotlib figure object
- `ax`: the Matplotlib axis object

The object includes `.plotfig()` and `.savefig()` methods for convenience.

## USAGE EXAMPLE

First, run `KEGGaNOG` in single-sample mode

> Where to get demo data? [Here](https://github.com/iliapopov17/KEGGaNOG/wiki)

```
! KEGGaNOG -i demo_data/LaPla/LaPla.emapper.annotations -o KEGGaNOG_single_output
```

Then user can easily build a `barplot` on `KEGGaNOG` output

```python
import kegganog as kgn
import pandas as pd

df = pd.read_csv("KEGGaNOG_single_output/SAMPLE_pathways.tsv", sep="\t")

kgnbar = kgn.barplot(df,
    figsize = (8, 10),
    sort_order="descending",
    yticks_fontsize = 8, 
    cmap = "Blues",
)

# To plot a fig please use:
kgnbar.plotfig()
```

**Sample output**:

![image](https://github.com/user-attachments/assets/81d69bef-f69c-4960-b2d3-73e348e3853a)

`kgn.barplot()` returns an object containing the barplot figure and axis, so, user is able to further customize its plot!<br>
E.g. user wants to divide pathways with completeness > 0.5 and < 0.5:
```python
kgnbar.ax.axvline(0.5, color="red", linestyle="--")

kgnbar.plotfig()
```

**Sample output**:

![image](https://github.com/user-attachments/assets/0f9e45a5-c06a-4af4-a730-4ac41cdee982)

For saving a plot please use:

```python
kgnbar.savefig("pic_name.png", dpi=600)
```