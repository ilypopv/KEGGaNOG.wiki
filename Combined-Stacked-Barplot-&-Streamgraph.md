Stacked Barplot and Streamgraph can be combined to provide the most comprehensive view on pathway completeness grouped by functional categories across samples possible.

## Step 1: Create Stacked Barplot

> Detailed instructions can be found at [`Stacked Barplot API`](https://github.com/iliapopov17/KEGGaNOG/wiki/Stacked-Barplot-API) page

```python
df = pd.read_csv("KEGGaNOG_multi_output/merged_pathways.tsv", sep="\t")

kgnstbar = kgn.stacked_barplot(
    df,
    figsize=(14, 7),
    cmap="tab20",
    xlabel="Samples",
    ylabel="Completeness",
    xticks_fontsize=12,
    # To create combined figure it is VERY important to use `None` background_color
    background_color=None
    )

# Save the figure using `transparent= False `
kgnstbar.savefig("kgnstbar.png", transparent=False)
kgnstbar.plotfig()
```

**Sample output:**

![kgnstbar_OLD](https://github.com/user-attachments/assets/a7a18351-1c55-4d98-9f98-4a2815e41d1a)

## Step 2: Create Streamgraph

> Detailed instructions can be found at [`Streamgraph API`](https://github.com/iliapopov17/KEGGaNOG/wiki/Streamgraph-API) page

```python
df = pd.read_csv("KEGGaNOG_multi_output/merged_pathways.tsv", sep="\t")

kgnstream = kgn.streamgraph(
    df,
    figsize=(14, 7),
    cmap="tab20",
    # To create combined figure it is VERY important adjust fill_alpha
    fill_alpha=0.2,
    xlabel="Samples",
    ylabel="Completeness",
    edgecolor="black",
    xticks_fontsize=12,
    # To create combined figure it is VERY important to use `None` background_color
    background_color=None
    )

# Save the figure using `transparent=True`
kgnstream.savefig("kgnstream.png", transparent=True)
kgnstream.plotfig()
```

**Sample output:**

![kgnstream_OLD](https://github.com/user-attachments/assets/c869ccd2-86d9-4966-83fd-5daeb48984b6)

## Step 3: Create combined figure

### With transparent background

```python
from PIL import Image

# Load both images as RGBA
bottom = Image.open("kgnstream.png").convert("RGBA")
top    = Image.open("kgnstbar.png").convert("RGBA")

# Paste the top image over the bottom using its own alpha channel
bottom.paste(top, (0, 0), top)

# Save &/or show
bottom.save("combined.png")
bottom.show()
```

**Sample output:**

![combined_final_OLD](https://github.com/user-attachments/assets/8ed41618-6107-499a-babb-05fb0c7c1e5b)

### With white background

```python
from PIL import Image

# Load both images as RGBA
bottom = Image.open("imgs/kgnstream.png").convert("RGBA")
top    = Image.open("imgs/kgnstbar.png").convert("RGBA")

# Paste the top image over the bottom using its own alpha channel
bottom.paste(top, (0, 0), top)

# Now flatten onto a white background
white_bg = Image.new("RGB", bottom.size, (255, 255, 255))
# Use alpha as mask
white_bg.paste(bottom, mask=bottom.split()[3])  

# Save &/or show
white_bg.save("combined_white.png")
white_bg.show()
```

**Sample output:**

![combined_white_OLD](https://github.com/user-attachments/assets/f910ae87-e97a-420a-87d1-9b022ef690db)