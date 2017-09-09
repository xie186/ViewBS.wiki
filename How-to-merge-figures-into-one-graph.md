# How to merge figures into one graph

## Use script in ViewBS to do so:

Example as below:

```

```

```

p1 <- readRDS("")
p2 <- readRDS("")

plot2by2 <- plot_grid(p1, NULL, NULL, p2,
                      labels=c("A", "B", "C", "D"), ncol = 2)

save_plot("plot2by2.png", plot2by2,
          ncol = 2, # we're saving a grid plot of 2 columns
          nrow = 2, # and 2 rows
          # each individual subplot should have an aspect ratio of 1.3
          base_aspect_ratio = 1.3
          )
```

Here is how `plot2by2.png` looks like:


