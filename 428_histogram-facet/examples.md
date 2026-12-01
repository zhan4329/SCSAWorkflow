---
last_edited: "2026-11-30 20:28 EST"
---
<!-- Update `last_edited` whenever this file is edited. -->

# Selected Figures

These figures from [SCSAWorkflow PR #428](https://github.com/FNLCR-DMAP/SCSAWorkflow/pull/428) show the new faceted layout alongside existing grouped layouts, including long-label and many-group examples.

The figures are from the [testing notebook](https://github.com/zhan4329/SCSAWorkflow/blob/3fcf228fe38d3b88f3b8aa4c2d4c5d8320372315/notebooks/test_histogram_facet_light_template.ipynb). Refer to it for the code and settings used to generate them.

## Provide Faceted Layouts

These figures show `CD21` grouped by `broad_cell_type`. The existing grouped-together path places all groups on one set of axes, while the grouped-separate path stacks a plot for each group. The new faceted path arranges the groups in a grid with shared axes.

### Existing Grouped-Together Path

![Existing grouped-together path](./images/grouped-together.png)

### Existing Grouped-Separate Path

![Existing grouped-separate path](./images/grouped-separate.png)

### New Faceted Path

![New faceted path](./images/facet.png)

## Fix Long Labels Issue

These figures show `detailed_cell_type` grouped by `broad_cell_type`. In the existing grouped-separate layout, long category labels overlap neighboring plots. The faceted layout leaves room for the labels within the grid.

### Existing Grouped-Separate Path with Long Labels

![Existing grouped-separate path with long labels](./images/grouped-separate_long-label.png)

### New Faceted Path with Long Labels

![New faceted path with long labels](./images/facet_long-label.png)

## Adaptive Grid Layout in Faceted Path

This figure shows `renamed_clusters` faceted by `detailed_cell_type` with more groups. The adaptive grid arranges them across more columns.

![New faceted path with more groups](./images/facet_more-groups.png)
