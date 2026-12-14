# MedVision-RAG

Chest X-ray image-report retrieval on IU X-Ray (OpenI), the first stage of a
planned evidence-grounded retrieval-augmented (RAG) system.

**Research prototype only. Not for clinical use.**

## Research question
Can image-text representation learning combined with evidence retrieval improve
the relevance and factual grounding of chest X-ray interpretation?

## Status
| Part | State |
| --- | --- |
| Data download and preparation | Written |
| Cached embeddings, projection training, retrieval metrics | Written |
| BiomedCLIP zero-shot baseline | Written |
| Retrieval of similar cases, cited explanations, app | Planned |

The smoke test (synthetic data) covers preparation, splitting, training and
metrics. There are no results on real data yet.

## How it works
1. Frozen DenseNet-121 (ImageNet) encodes images; frozen PubMedBERT encodes reports.
2. Small projection heads map both into one space, trained with contrastive loss.
   Identical reports count as positives, not negatives.
3. Test-set retrieval is scored in both directions.

## Files
| File | Purpose |
| --- | --- |
| `src/download.py` | Download and extract the dataset |
| `src/prepare.py` | Parse XML reports into `data/studies.csv` with splits |
| `src/embed.py` | Cache image and text embeddings |
| `src/train.py` | Train projection heads and score the test split |
| `src/metrics.py` | Recall@K, MRR, label precision@K |
| `src/baseline.py` | Score BiomedCLIP embeddings |
| `tests/smoke.py` | End-to-end check without downloads |

## Get started: the zip file
Everything runs from `MedVision-RAG.zip`. Get the zip first, then follow these steps.

1. Download `MedVision-RAG.zip` (ask the project owner for it if you don't have it).
2. **Local:** extract it (Windows: right-click, then Extract All). Open the
   extracted `MedVision-RAG` folder (the one containing `requirements.txt`) in
   VS Code and follow "Run locally".
3. **Colab:** don't extract it on your computer. Upload the zip and follow
   "Run on Google Colab".

## Run locally (Windows PowerShell)
A GPU with 4 GB memory is the target. Run from the extracted project folder.

    python -m venv .venv
    .venv\Scripts\Activate.ps1
    pip install torch torchvision --index-url https://download.pytorch.org/whl/cu126
    pip install -r requirements.txt
    python tests/smoke.py
    python src/download.py          # about 1.4 GB
    python src/prepare.py --reports data/reports --images data/png
    python src/embed.py --images data/png
    python src/train.py --seed 0
    python src/embed.py --images data/png --encoder biomedclip --out data/clip.pt
    python src/baseline.py data/clip.pt

On macOS or Linux, activate with `source .venv/bin/activate` and install torch
with the command for your system from pytorch.org.

## Run on Google Colab
Select a GPU runtime, then:

    from google.colab import files
    files.upload()   # choose MedVision-RAG.zip
    !unzip -q -o MedVision-RAG.zip
    %cd MedVision-RAG
    !pip install -q -r requirements.txt

Run the same `python` commands as above, each prefixed with `!`.
Copy `data/*.pt`, `data/studies.csv` and results to Drive before the session ends.

## Outputs
- `data/studies.csv`: one row per study
- `data/embeddings.pt`, `data/clip.pt`: cached embeddings
- `data/projector.pt`: trained heads (overwritten by each run)
- Test metrics: printed as JSON

## Reading the results
- **Recall@K / MRR:** how high the correct report or image ranks.
- **label_P@5:** share of retrieved studies with a matching MeSH tag. Compare it
  with `label_P@5_chance`.
- Run seeds 0, 1 and 2 and report the mean and spread.

## Limitations
- Splits are by unique report text; no patient ID is used.
- Small, single-source dataset, so results may not generalise.
- Encoders are not fine-tuned.

## Data
IU X-Ray from Open-i (https://openi.nlm.nih.gov), Demner-Fushman et al., 2016.
Check its terms of use. Do not commit the data or checkpoints.
