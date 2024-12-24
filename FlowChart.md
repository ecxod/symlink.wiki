# Flowchart


```mermaid
---
title: Ecxod\\Symlink\\symlink()
---

%%{init: {"flowchart": {"htmlLabels": false}, "themeVariables": {"nodeTextAlign": "left"}}}%%
flowchart TB
    A@{ shape: lean-l, label: "namespace Ecxod\\Symlink" }
    B["`use function Ecxod\Funktionen{logg}`"]
    A ~~~ B
    B ~~~ protectedArrays ~~~ protectedStrings
    protectedArrays["
        -Array: $chartjs
        -Array: $dist
        -Array: $font
        -Array: $icons
        -Array: $jquery
        -Array: $prismjs
        -Array: $popperjs
        -Array: $mathjax
        -Array: $tinymce
    "]
    protectedStrings["
        -string: $workspace
        -string: $documentroot
        -string: $doxygenfolder
        -string: $staticfolder
        -string: $staticfolder_bs
        -string: $popperfolder
    "]


```