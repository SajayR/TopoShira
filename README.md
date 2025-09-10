We pretrain a ViT with a topographic smoothness prior so neighboring weights encode related features.
For each new task, we learn K%-sparse in-place edits on the same MLP-out layers—no branches, just overwrite.
Locality ⇒ disjoint patches ⇒ near-orthogonal adapters, which reduces interference and improves zero-shot fusion.
We report accuracy, forgetting, fusion drop, and mask overlap/compactness under identical budgets.