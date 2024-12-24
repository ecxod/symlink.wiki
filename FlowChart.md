# Flowchart


```mermaid
---
title: Ecxod\\Symlink\\symlink()
---

%%{init: {"flowchart": {"htmlLabels": false}} }%%
flowchart TB
    A@{ shape: lean-l, label: "namespace Ecxod\\Symlink" }
    B["`use function Ecxod\Funktionen{logg}`"]
    A --> B

    subgraph Arrays
    direction TB
        chartjs["Array: $chartjs"]
        dist["Array: $dist"]
        font["Array: $font"]
        icons["Array: $icons"]
        jquery["Array: $jquery"]
        prismjs["Array: $prismjs"]
        popperjs["Array: $popperjs"]
        mathjax["Array: $mathjax"]
        tinymce["Array: $tinymce"]
    end
    B --> Arrays



```