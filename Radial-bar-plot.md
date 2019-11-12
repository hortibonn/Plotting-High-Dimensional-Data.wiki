## Radial bar plots

Plots of high dimensional data do not always need an x-axis to be easy to read. In this case we sometimes compress it to a point using [polar coordinates](https://ggplot2.tidyverse.org/reference/coord_polar.html). For showing off options for radial bar plots we created an example data set with a factor variable using the `data.frame` and `sample` functions in base R.

```{r }
DF <- data.frame(variable = as.factor(1:10),
                 value = sample(10, replace = TRUE))
```

We also created a function to compute the standard error of the mean to represent some of the uncertainty in the data using the `sqrt` and `length` functions in base R and the `var` from the `stats` library.

We use the same data to create a radial bar plot using the functions above and the `ggplot2` library.

### Radial bar plots with a number of factor variables

Create a data set for radial plots with with three factor variables.

```{r }
DF2 <- data.frame(name = rep(letters[1:3], length.out = 30),
                 variable = as.factor(1:5),
                 factor_variable = rep(letters[4:7], length.out = 30),
                 value = sample(10, replace = TRUE))
```

Plot radial plots with three factor variables.

```{r multi_plot, fig.width=7, fig.height=7}
multi_plot <- ggplot(DF2, aes(variable, value, fill = variable)) +
  geom_bar(width = 1, stat = "identity", color = "white") +
  geom_errorbar(aes(ymin = value - se(DF2$value), 
                    ymax = value + se(DF2$value), 
                    color = variable), 
                width = .2) + 
  scale_y_continuous(breaks = 0:nlevels(DF2$variable)) +
  theme_minimal() +
  coord_polar()
```

Plot with rows as names and columns as variables `factor_variable`.

```{r fig.width=7, fig.height=7}
# Rows are name and columns are factor_variable
multi_plot + facet_grid(name ~ factor_variable)
```

Plot with bars going around the circle.

```{r fig.width=7, fig.height=7}
# Rows are name and columns are factor_variable
multi_plot +
  coord_polar(theta="y")+ 
  facet_grid(name ~ factor_variable)
```

More on making polar barplots from [this blog](http://rstudio-pubs-static.s3.amazonaws.com/72298_c1ba7f77276a4f27a0f375cadc9fac5d.html).