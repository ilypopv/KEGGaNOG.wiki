# `Correlation_network` FUNCTION

This API generates a correlation network based on completeness values from `KEGGaNOG` multi-sample output. Correlation coefficients are calculated for each pathway pair across samples, and a network graph is built using significant correlations above a threshold.

>The stronger the correlation the bolder the line

```
correlation_network(df, threshold=0.5, ...)
```

### PARAMETERS

| PARAMETER | DESCRIPTION |
|-----------|-------------|
| `df` | Input data as a pandas DataFrame<br>**TYPE**: `pd.DataFrame` |
| `figsize` | Size of the figure (width, height)<br>**TYPE**: `Tuple[int, int]`<br>**DEFAULT**: `(12, 6)` |
| `threshold` | Minimum correlation value to include edge in the network<br>**TYPE**: `float`<br>**DEFAULT**: `0.5` |
| `node_size` | Size of the nodes<br>**TYPE**: `float`<br>**DEFAULT**: `700.0` |
| `node_color` | Fill color of nodes<br>**TYPE**: `str`<br>**DEFAULT**: `"#A3D5FF"` |
| `node_edgecolors` | Edge color of nodes<br>**TYPE**: `str`<br>**DEFAULT**: `"#03045E"` |
| `node_linewidths` | Width of node borders<br>**TYPE**: `float`<br>**DEFAULT**: `1.5` |
| `label_fontsize` | Font size of node labels<br>**TYPE**: `float`<br>**DEFAULT**: `8.0` |
| `label_color` | Font color of labels<br>**TYPE**: `str`<br>**DEFAULT**: `"#03045E"` |
| `label_verticalalignment` | Vertical alignment of labels<br>**TYPE**: `str`<br>**DEFAULT**: `"center"` |
| `label_horizontalalignment` | Horizontal alignment of labels<br>**TYPE**: `str`<br>**DEFAULT**: `"center"` |
| `label_weight` | Font weight of labels<br>**TYPE**: `str`<br>**DEFAULT**: `"normal"` |
| `edge_cmap` | Colormap for edge correlation strength<br>**TYPE**: `matplotlib.colors.Colormap`<br>**DEFAULT**: `plt.cm.coolwarm` |
| `cbar_size` | Width of the colorbar<br>**TYPE**: `float`<br>**DEFAULT**: `0.5` |
| `title` | Plot title<br>**TYPE**: `str or None`<br>**DEFAULT**: `None` |
| `title_fontsize` | Font size of title<br>**TYPE**: `float`<br>**DEFAULT**: `16.0` |
| `title_color` | Font color of title<br>**TYPE**: `str`<br>**DEFAULT**: `"black"` |
| `title_weight` | Font weight of title<br>**TYPE**: `str`<br>**DEFAULT**: `"normal"` |
| `title_style` | Font style of title<br>**TYPE**: `str`<br>**DEFAULT**: `"normal"` |
| `background_color` | Background color of the figure<br>**TYPE**: `str`<br>**DEFAULT**: `"white"` |
| `save_matrix` | Optional file path to save the correlation matrix as CSV<br>**TYPE**: `str or None`<br>**DEFAULT**: `None` |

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

Then use the correlation network plot function:

```python
import kegganog as kgn
import pandas as pd

df = pd.read_csv("KEGGaNOG_multi_output/merged_pathways.tsv", sep="\t")

kgnnet = kgn.correlation_network(
    df,
    node_size=780,
    label_fontsize=7,
    figsize=(8,5)
)

# To show the plot:
kgnnet.plotfig()
```

**Sample output**:

![image](https://github.com/user-attachments/assets/e76057b9-bcfd-4ba9-a4cf-cb7b4269441a)

To save the figure:

```python
kgnnet.savefig("corrnet_plot.png", dpi=600)
```

To export the correlation matrix as CSV:

```python
kgn.correlation_network(df, save_matrix="correlation_matrix.csv")
```