# cmp5103-project-tot
# TESTING TREE OF THOUGHTS WITH OPEN LANGUAGE MODELS: PARAMETER EFFECTS AND ERROR ANALYSIS ON GAME OF 24.

This course project aims to test the Tree of Thoughts (Yao et al., 2023) with the Qwen language models on Google Colab instead of the API using its official open source repository, evaluating the effect of varying parameter settings on output quality.

**Paper:** Yao et al., *Tree of Thoughts: Deliberate Problem Solving with Large Language Models* 
**Original code:** https://github.com/princeton-nlp/tree-of-thought-llm

**Note:** This repository is not the official implementation. It builded based on the public code and tested with parameters setting. 

### Changes inside `models.py`
1.**Model Replacement:** Local Qwen2.5 Instruct model (size chosen with `model`, default 7B) instead of the OpenAI API.
2. **Environment Adaptation:** The codebase was adapted to run directly on **Google Colab** without requiring local installation (`setup.py`).
3. **Parameter Testing:** Different outputs were evaluated by varying `temperature` and ToT-specific branching parameters to test the model's outputs.

## How to Run
1. Open the `.ipynb` file in the repository with **Google Colab**.
2. Set the runtime type to **GPU (T4 or higher)**.
3. Run the cells sequentially.

## Setup (Google Colab, GPU T4 runtime)
!git clone https://github.com/princeton-nlp/tree-of-thought-llm.git. => downloading the official code.                                      
%cd tree-of-thought-llm
!pip install -q -e . --no-deps 
!pip install -q numpy pandas sympy tqdm transformers accelerate torch => installing the necessary libraries.

q:quiet => it shows only important information. e:editable => Installs the project as an editable mode package. n-deps => it helps to to prevent the overwriting of conflicting versions

To change the model: model = "Qwen/Qwen2.5-7B-Instruct"` 

## Limitations

- Very small samples (1 to 3 per run in the earliest runs).
- Several settings changed between some runs, so effects cannot be attributed to one setting.

## Citation & AI Usage

The original codebase was cloned, and models.py was written to adapt Qwen models insead of API with AI assistance, then reuired changes applied based on the parameter outputs.







