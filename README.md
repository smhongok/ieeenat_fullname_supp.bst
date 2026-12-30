# CVPR Supplementary Material Citation Format (`.bst` File)
Are you having trouble formatting citations for your CVPR supplementary material?

This repository provides a `.bst` [file](ieeenat_fullname_supp.bst) that modifies the citation format from `[1]` to `[S1]`. 

The file is based on `ieeenat_fullname.bst` and is tailored for supplementary materials in CVPR submissions.  

Feel free to use it for your CVPR supplementary material to meet the required citation format.

# How to use
1. Download [ieeenat_fullname_supp.bst](ieeenat_fullname_supp.bst) and upload to overleaf.
2. Add the following to your `.tex` file for the supplementary material:
```
{
    \small
    \bibliographystyle{ieeenat_fullname_supp}
    \bibliography{refs}
}
```

# Examples
<div style="display: flex; align-items: flex-start;">
  <img src="body.png" alt="Image 1" style="height: 200px; margin-right: 10px;">
  <img src="refs.png" alt="Image 2" style="height: 200px;">
</div>

# About me
https://smhongok.github.io
