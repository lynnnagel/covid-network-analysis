# How COVID-19 spread in South Korea: a network view

Course project for Network Science at Bar-Ilan University (team of two).

We turned 5,164 patient records into a directed network of who infected whom, then asked what the shape of that network says about the outbreak.

![Transmission network, node size = degree, color = infection case](network_viz_by_case.png)

## The data

`PatientInfo.csv` from the [Data Science for COVID-19 in South Korea (DS4C)](https://www.kaggle.com/datasets/kimjihoo/coronavirusdataset) dataset on Kaggle, based on reports from the Korea Disease Control and Prevention Agency. The CSV isn't included here (license: CC BY-NC-SA 4.0). Download it from Kaggle and put it next to the notebook.

- **Nodes:** patients (`patient_id`)
- **Edges:** infector → infected, from the `infected_by` column. A patient can list more than one possible infector, so each one gets its own edge. Ids that aren't patients in the table are skipped.

## What we found

| Measure | Result |
| --- | --- |
| Patients (nodes) | 5,164 |
| Transmission links (edges) | 1,340 |
| Patients with no recorded link to anyone | 3,458 (67%) |
| Connected components | 3,838 |
| Largest component | 67 patients (two components tie at this size) |
| Clustering coefficient | 0 (no triangles: A infects B and C, but B and C don't infect each other) |
| Biggest single spreader | 51 people |
| Communities (Louvain) | 383, modularity 0.99 |
| Largest component: diameter / avg. path | 6 / 2.42 |

**1. A few people drove a lot of the spread.** The degree distribution has a heavy tail: most patients infected nobody or one person, while one patient infected 51.

**2. Random networks don't explain it.** An ER random graph with the same number of nodes and edges has a largest component of only 12 and a max degree of 4. A configuration model with the exact same degrees grows a component of 701. So it's not just *how many* contacts people had, but *who* was connected to whom: the real network is split into small, separate outbreaks.

**3. Communities match real clusters.** Louvain found 383 communities. In 8 of the 10 largest, more than 94% of patients share the same recorded infection case, so the algorithm recovered real outbreak clusters without being told about them.

**4. Remove the hubs and the outbreak falls apart.** Removing the 4 most-connected patients shrinks the largest component to 57% of its size, and 18 removals bring it to 27%. Removing 120 random patients barely changes it (91%).

![Targeted attack vs. random failure](resilience_curve.png)

![Degree distribution: real network vs. random models](degree_comparison_loglog.png)

## Run it

```
pip install -r requirements.txt
jupyter notebook covid_network_analysis.ipynb
```

The package is called `python-louvain`, but it's imported as `community`. The notebook saves all plots next to itself.

## How it's built

`covid_network_analysis.ipynb` runs six steps:

1. **Build the graph** from the CSV, with metadata (sex, age, province, infection case) on each node
2. **Basic analysis:** components, clustering coefficient, log-log degree distribution
3. **Random-model comparison:** ER (`gnm_random_graph`) and configuration model, same size and degrees
4. **Community detection:** Louvain, checked against the recorded infection case
5. **Topology and resilience:** diameter, average path, and a targeted-vs-random node removal simulation (20 random runs averaged)
6. **Visualization:** the network drawn with node size by degree and color by infection case

Fixed random seeds (42) everywhere, so the results are the same on every run. When two components tie for the largest, the one with the bigger hub is picked, so that choice is fixed too.
