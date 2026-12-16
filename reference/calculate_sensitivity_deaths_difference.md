# Calculate sensitivity deaths difference

For a specific sensitivity scenario provide a table of the deaths
averted for each model and the difference between the model outcomes

## Usage

``` r
calculate_sensitivity_deaths_difference(
  result,
  outcome = "pop_mort",
  x_scale = 1,
  y_scale = 1
)
```

## Arguments

- result:

  output of
  [`load_sensitivity_analysis_data()`](https://sempwn.github.io/pss-model-comparison/reference/load_sensitivity_analysis_data.md)

- outcome:

  sensitivity analysis set. Default is `"pop_mort"`

- x_scale:

  sensitvity analysis value for x

- y_scale:

  sensitivity analysis value for y

## Value

[`dplyr::tibble()`](https://tibble.tidyverse.org/reference/tibble.html)
