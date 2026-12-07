# EvidenceSurvivalBench

Benchmark manifests and recorded verdict trajectories for *Will This Answer Survive More Search? Forecasting Evidence Fragility in Generative Search*, by Xingfu Zhou and Pengfei Wang (AAAI-27). The task is to forecast whether a verdict will change as more evidence becomes available, when the first change occurs, and whether it corrects or introduces an error.

| Collection | Claims | Claim–generator trajectories | Use in the paper |
| --- | ---: | ---: | --- |
| `base` | 1,200 | 1,200 | Fragility prevalence and timing. The train/dev/test split is 720/240/240. |
| `development` | 236 | 1,174 | Model and search-policy selection across five generators. Six claim–generator combinations are missing. |
| `confirmation` | 180 | 900 | Frozen evaluation across five generators on 90 news and 90 science claims. |
| `live-web` | 120 | 120 | A separate retrieval snapshot for claims drawn from the base collection. |

## Reading the data

Each file in `data/` contains gzip-compressed UTF-8 JSON Lines. Join files **within the same collection** by `claim_id`. A trajectory is identified by its claim and generator model.

- **Claims** carry the domain, split, cohort, benchmark gold verdict, cutoff, upstream dataset and SHA-256 of the claim text. Base, confirmation and live-Web records also give a source record ID. Development claim IDs carry the upstream record identifier. Original claim wording can be looked up in AVeriTeC, SciFact or Evidence Inference 2.0.
- **Trajectories** carry the generator model, prompt hash and ordered steps. Each step gives the verdict, confidence, cumulative search count and ordered evidence observations with root IDs, stances, ranks and source classes. Page and root IDs should be interpreted in the context of their claim. For development and confirmation the step records also include answer-generation token counts where recorded.
- **Sources** provide URL and text fingerprints for matching source snapshots. In the base and live-Web collections, look up observations by claim, query and evidence ID. For development and confirmation use the claim, retrieval query class and rank. The shared `public-source-links` file resolves a subset of URL fingerprints to public archive or scholarly record URLs. Other sources have fingerprint metadata only. Raw third-party passages and full pages remain with their original sources.

The five online prefixes are direct top-5, direct top-20, reverse search, origin tracing and official/registry search. Base and live-Web trajectories also have a sixth record, `curated_pool`, for offline adjudication. For the online horizon use the first five records. In the development collection the original split labels identify component partitions of the development pool; the frozen evaluation is in the separate confirmation collection.

## Example

Count natural-cohort claims whose verdict changes at least once within the five online prefixes (Figure 2). Run this from the repository root with Python 3.

```python
import gzip
import json

def records(path):
    with gzip.open(path, "rt", encoding="utf-8") as stream:
        yield from map(json.loads, stream)

natural = {
    row["claim_id"]
    for row in records("data/base-claims.jsonl.gz")
    if row["cohort"] == "natural"
}
flips = 0
for row in records("data/base-trajectories.jsonl.gz"):
    if row["claim_id"] in natural:
        verdicts = [step["predicted_verdict"] for step in row["steps"][:5]]
        flips += any(verdict != verdicts[0] for verdict in verdicts[1:])
print(flips, len(natural))  # 253 800
```
