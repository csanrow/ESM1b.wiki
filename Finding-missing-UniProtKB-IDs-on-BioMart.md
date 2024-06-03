ESM1b ([paper](https://www.nature.com/articles/s41588-023-01465-0), [visualization tool](https://huggingface.co/spaces/ntranoslab/esm_variants)) is a 650-million-parameter protein language model able to predict all ~450 million possible missense variant effects in the human genome. It is particularly helpful for supplementing variant annotations to determine pathogenicity.

# Parsing through VEP input

An example file of VEP annotations can be used to test implementation. It includes 36 risk variants for coccidioidomycosis compiled from previous literature by Samantha L. Niles-Jensen.