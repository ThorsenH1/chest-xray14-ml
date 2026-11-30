# Chest X-ray finding classification

**Final research report · NIH ChestX-ray14**

**0.83727** macro AUROC · **0.32211** macro average precision · **25,596** official test images

## Abstract

This study compared transfer learning, high-resolution fine-tuning, calibrated ranking ensembles and cross-finding context for identifying 14 findings in frontal chest radiographs. The final context ensemble combines BioViL-T, a ConvNeXt model trained at 384 pixels with focal loss, and CXR-CLIP adapted to 384 pixels. On the official NIH test set, its macro AUROC was 0.83727 with a patient-bootstrap 95% interval of 0.83182-0.84220. The estimated gain over the simpler ensemble was small and the paired interval included zero. A post-training audit reconstructed scores and compared the original validation F1 policy with thresholds targeting 90% or 95% sensitivity on validation. A synthetic image experiment illustrates score sensitivity to localized pixel changes.

## Research questions

1. How much do larger inputs and diverse pretrained models improve cross-finding ranking?
2. Does information from other findings add measurable value on a locked benchmark?
3. How many labeled findings are missed under different threshold policies, and what review workload accompanies lower thresholds?
4. What can a local perturbation reveal about an image classifier's behavior?

**Reading order.** Cohort and splits → model and tuning → official comparison → thresholds and errors → example → interpretation → reproducibility and sources.

<!-- page -->

## 1. Cohort, outcome and split

The NIH release contains frontal chest radiographs and findings extracted from associated reports. The task is multi-label classification. Each input can have zero, one or multiple findings. A finding contributes its own binary label and score, so a single image can contribute to as many as 14 confusion matrices.

| Partition | Usable images | Patients | Purpose |
| --- | ---: | ---: | --- |
| Train | 76,084 | 24,643 | Fit models and preprocessing tied to training |
| Validation | 10,411 | 3,361 | Compare candidates, fit ensemble and choose thresholds |
| Official test | 25,596 | 2,797 | Evaluate frozen candidates and count benchmark errors |

The working manifest contains 112,091 usable images. The release lists 112,120. The duplicate-aware preparation preserves the official evaluation boundary and assigns development patients as groups. Input integrity, filename-to-label resolution, duplicate metadata and partition overlap are checked before model comparison. Keep the manifest and its split receipt when reproducing this analysis. Changing eligibility or grouping changes the experiment.

The endpoints are atelectasis, cardiomegaly, effusion, infiltration, mass, nodule, pneumonia, pneumothorax, consolidation, edema, emphysema, fibrosis, pleural thickening and hernia. A negative benchmark label means that the release did not assign the finding. Report extraction, reader variation and the image/report relationship can produce label errors. Some disagreement between predictions and benchmark labels may reflect those errors.

**Independent unit for resampling.** Patients can contribute repeated radiographs. The AUROC interval resamples patients, preserving the related images in each draw. Threshold count tables instead count finding-image pairs and explicitly identify that denominator. One review of an image could resolve several flags.

<!-- page -->

## 2. Model development

The initial runner prepares image manifests and benchmarks transfer-learning and feature-based candidates. The extended search evaluates different pretrained representations and score combinations. The winning path used three components with different image representations, each producing a 14-dimensional vector.

| Stage | Experiment or design choice | Selection logic |
| --- | --- | --- |
| Representations | General-purpose and chest-specific pretrained features, including BioViL-T and CXR-CLIP | Compare per-finding and macro validation ranking |
| Image detail | 384-pixel ConvNeXt and 384-pixel adaptation of CXR-CLIP | Test whether preserving additional image detail improves ranking |
| Loss | Compare focal training along the ConvNeXt path with other trained candidates | Use validation to rank models, retaining the focal variant in the final blend |
| Ensemble | Blend component scores per finding, then apply monotone logistic calibration | Learn from validation predictions and freeze weights and maps |
| Cross-finding context | Add regularized corrections from other finding scores and same-finding component disagreement | Freeze the context plan before comparing on the official test |
| Retrieval follow-up | DINO image-neighbor feature at 128 pixels | Review on validation only |

The ensemble first combines component scores for each finding. Context terms can then shift the score using evidence from other finding scores and the degree to which the components disagree for that finding. Calibration maps scores to the output scale. A context correction can change ranking, whereas a monotone one-dimensional calibration map preserves ordering except for ties. Class-wise thresholds are stored separately.

The search includes multiple checkpoints and hyperparameter settings. Dependent candidates share data, so small differences can come from validation reuse and stochastic optimization. Results should be interpreted alongside the per-finding results, paired comparisons and split protocol. [Extended experiments](RESEARCH.md)

<!-- page -->

## 3. Official ranking results

| Candidate | Evaluation | Macro AUROC | Macro AP |
| --- | --- | ---: | ---: |
| Simpler three-component ensemble | Validation | 0.86727 | - |
| Cross-finding context ensemble | Validation | 0.86776 | - |
| Simpler three-component ensemble | Official test | 0.83692 | - |
| **Cross-finding context ensemble** | **Official test** | **0.83727** | **0.32211** |

The selected context ensemble had a macro Brier score of 0.05510. Its patient-bootstrap 95% AUROC interval was 0.83182-0.84220. The change in test AUROC from adding context was +0.00036, with a paired 95% interval of -0.00017 to +0.00087. The two approaches therefore performed very similarly on this cohort. The point estimate supports the chosen reference for this report, and the uncertainty supports retaining the simpler ensemble as a comparison.

![Finding-level official comparison of the context and reference ensembles](figures/finding-context-test.png)

**Figure 1.** The macro score gives each finding the same weight. Performance varies by finding. AUROC measures ranking over cutoffs. Average precision reflects retrieving positives and is affected by label frequency. The Brier score describes squared error of the reported probabilities and can be dominated by the many negative labels. None of these metrics identifies the operating cutoff.

Image-neighbor retrieval produced a validation gain of about 0.00002 with a paired interval including zero. It was not advanced to another official test comparison.

<!-- page -->

## 4. Missed findings and review burden

A false negative is a benchmark-positive finding that scores below its cutoff. A false positive is a benchmark-negative finding that exceeds or equals its cutoff. The clinical significance of a miss depends on the finding, its acuity and the intended workflow. If an output could delay review of a time-sensitive finding, sensitivity becomes a priority. Lower thresholds can create extra flags and compete for reviewer attention.

The audit verified the frozen score files against the evaluation manifest and reconstructed the published AUROC and original operating metrics. For each finding it set a separate cutoff from validation positives to reach at least the target sensitivity, counting ties as positive. All cutoffs were then applied to the same official test. The selected neural model and its scores remained fixed. Test outcomes were used to describe the trade-off.

| Policy | Test sensitivity | Test specificity | TP | FN | FP | TN |
| --- | --- | --- | --- | --- | --- | --- |
| Historical F1 | 44.2% | 90.6% | 15,614 | 11,592 | 28,607 | 302,531 |
| 90% validation sensitivity | 93.0% | 49.7% | 25,550 | 1,656 | 164,329 | 166,809 |
| 95% validation sensitivity | 96.6% | 36.3% | 26,542 | 664 | 208,738 | 122,400 |

**Count unit.** This table combines 14 finding decisions per image. Sensitivity and specificity are macro averages across findings. The summed counts do not define those macro averages, and they do not represent unique patients. Cutoffs targeted on validation can miss their target on the official test because score distributions and label frequencies change.

| Finding | F1 misses | 90% policy misses | 95% policy misses | False positives at F1 → 95% |
| --- | --- | --- | --- | --- |
| Pneumothorax | 906 | 114 | 42 | 1,971 → 13,065 |
| Effusion | 1,624 | 236 | 83 | 3,172 → 14,756 |
| Pneumonia | 493 | 51 | 31 | 646 → 18,802 |

The audit JSON contains both validation and test counts for all findings and policies. The three example findings illustrate why an overall cutoff summary is insufficient for an application that assigns different urgency to different findings. [Aggregate threshold audit](figures/closing-threshold-audit.json)

<!-- page -->

## 5. Where did the score respond?

The example uses a generated chest radiograph and an edited copy with a localized simulated opacity. The frozen context model returned an effusion score of **0.03203** for the original and **0.03273** for the edited version. Blurring the most score-responsive tile produced **0.03411**. The largest response was among 49 local probes. The procedure changes pixels in one region at a time and reruns the actual scoring path.

![Synthetic effusion perturbation and local score changes](examples/context-region-probe.png)

**Figure 2.** The original, edit and local intervention provide a controlled way to see how the score changes. The highest-scoring region in a signed perturbation map is the region with the largest effect under that particular intervention. A blur can remove evidence, remove distracting structure or introduce a new texture. The score can rise after a blur.

The separate BioViL-T localization experiment used 984 reference annotations over 880 images. Its score-map peak intersected the reference box in 4.2% of annotations, compared with about 7.6% for a uniform-location baseline and 21.5% for a central-location baseline. These estimates concern that model and peak-to-box method. Together the experiments support teaching with perturbation while reserving lesion localization for methods validated directly on location labels. [Image explanation protocol](WHERE-THE-MODEL-LOOKS.md)

<!-- page -->

## 6. Interpretation and limitations

**Primary conclusion.** The best official macro AUROC was 0.83727. The result describes multi-label ranking on this benchmark, with substantial variation across findings. The dataset and protocol did not yield 0.90. The cross-finding correction changed aggregate performance very little on the official test.

**Operating conclusion.** Sensitivity is the fraction of labeled positives flagged. Specificity is the fraction of labeled negatives left unflagged. A lower threshold can be appropriate when the workflow assigns a high cost to missed cases. The decision still depends on how many more alerts must be reviewed, auditor confidence in the labels, and whether an alert changes downstream action. A false negative is defined per benchmark label and does not establish a clinical miss without independent reference review. [FDA diagnostic accuracy guidance](https://www.fda.gov/regulatory-information/search-fda-guidance-documents/statistical-guidance-reporting-results-studies-evaluating-diagnostic-tests-guidance-industry-and-fda)

**External validity.** All counting here uses one dataset and its annotation process. Hospitals, equipment and patient populations may differ. Multiple labels can share contextual and acquisition confounders. A real triage evaluation would specify which cases may be moved in the queue, ascertain the reference while blinded to model scores, and measure both delayed review and added workload across sites.

**Interpretability.** Scores can respond to image changes outside a lesion and can depend on acquisition artifacts. A reader can use the original/edit/tile experiment to understand a score's sensitivity. A local perturbation result cannot identify tissue pathology or validate clinical localization.

<!-- page -->

## Appendix A. Replication sequence

1. Obtain the NIH image release, metadata files and official train/test lists. Keep the data local. Set up the Python/CUDA and pretrained weight paths in the [project README](README.md).
2. Run the `chest` project runner to build the original and search caches. Keep the manifest, patient groups, checkpoint hashes and all validation predictions.
3. Follow the BioViL-T, ConvNeXt and CXR-CLIP recipes in the [research log](RESEARCH.md). Rebuild the high-resolution ranking lock, then the context plan, on development data.
4. Score the locked official images. Confirm the sample count, macro AUROC and per-finding metrics. Keep the test untouched during threshold fitting.
5. Run the shared `medimage.closing_threshold_audit` entry point with the artifact and cache roots. For a completed historical run, compare the generated aggregates with the audit JSON linked above.
6. Follow the [walkthrough](WALKTHROUGH.md) to compare the original and edited synthetic image. Expect 14 score values per input and signed local deltas for the effusion probe.

```powershell
pwsh -File scripts/Run-Project.ps1 -Task chest -Python $p -DataRoot $data `
    -InitialWeights $torchCache -WeightRoot $hf
& $p -m medimage.auc_predict --selection "$highResRank/selection.json" `
    --work $experiment --previous $search --original artifacts --weights $hf `
    --image $image --context-plan "$contextEvaluation/context-plan.json" `
    --output $prediction
```

Configuration paths are local. Reproduction of exact historical outputs requires the corresponding cache and checkpoint artifacts or a complete retraining run using the recorded recipe. Keep the pathology endpoint order fixed across manifest, checkpoints and predictions.

<!-- page -->

## Appendix B. Selected configurations and checks

| Setting | ConvNeXt focal | CXR-CLIP Swin |
| --- | ---: | ---: |
| Input / fine-tuning epochs | 384 pixels / 2 | 384 pixels / 2 |
| Batch / accumulation | 16 / 4 | 20 / 3 |
| Backbone / head learning rate | 0.000045 / 0.00016 | 0.000045 / 0.00017 |
| Class-weight exponent | 0.20 | 0.26 |
| Negative focal exponent | 0.75 | - |
| Dropout / seed | 0.28 / 5767 | 0.28 / 5781 |
| Standalone validation AUROC | 0.85296 | 0.85773 |

CXR-CLIP's 224-pixel parent reached 0.8478 standalone validation AUROC. The high-resolution candidate search covered 1,024 recipes, and three regularization strengths were compared for per-finding ranking weights. For finding context, the search crossed two input sets with three penalties, using five validation group folds. The selected penalty was 0.025. The context correction's largest observed test increase was for mass (+0.00414). Infiltration decreased by 0.00536. [Context and model configurations](RESEARCH.md#test-evidence-from-the-other-findings)

To rerun the threshold audit after reproducing the scores, point `$experiment` at the work root and place the high-resolution rank lock and context plan at the paths produced by the research recipes.

```powershell
& $p -m medimage.closing_threshold_audit --project chest --artifacts artifacts `
    --previous $search --work $experiment --chest-research "$experiment/evaluation" `
    --output closing-audit
```

For a positive validation count P and a target t, choose the score of the ceiling of P × t highest ranked positive. At test time use the fitted finding-specific cutoff once, and save marked counts with the score and split versions. A check of sensitivity 0.90 by construction on validation says nothing about a minimum sensitivity at an external site.

## References

- Wang et al. (2017). *ChestX-ray8* dataset construction and baseline methods. [CVPR paper](https://openaccess.thecvf.com/content_cvpr_2017/html/Wang_ChestX-ray8_Hospital-Scale_Chest_CVPR_2017_paper.html)
- National Institutes of Health. *ChestX-ray14 release.* [Data and metadata](https://nihcc.app.box.com/v/ChestXray-NIHCC)
- Sounderajah et al. (2025). *STARD-AI reporting guideline.* [Nature Medicine](https://doi.org/10.1038/s41591-025-03953-8)

<!-- page -->

## Appendix C. All 14 findings on the official test

The positives column gives the sensitivity denominator. Each sensitivity and false-negative count comes from the same frozen scores and cohort. The three rules use thresholds derived on validation.

| Finding | Positives | F1 sensitivity / FN | 90% policy sensitivity / FN | 95% policy sensitivity / FN |
| --- | ---: | ---: | ---: | ---: |
| Atelectasis | 3,279 | 53.9% / 1,512 | 92.1% / 260 | 96.5% / 114 |
| Cardiomegaly | 1,069 | 42.8% / 611 | 85.8% / 152 | 92.2% / 83 |
| Effusion | 4,658 | 65.1% / 1,624 | 94.9% / 236 | 98.2% / 83 |
| Infiltration | 6,112 | 81.3% / 1,146 | 94.8% / 319 | 98.1% / 116 |
| Mass | 1,748 | 47.9% / 910 | 92.6% / 129 | 97.4% / 45 |
| Nodule | 1,623 | 38.2% / 1,003 | 92.7% / 119 | 98.0% / 32 |
| Pneumonia | 555 | 11.2% / 493 | 90.8% / 51 | 94.4% / 31 |
| Pneumothorax | 2,665 | 66.0% / 906 | 95.7% / 114 | 98.4% / 42 |
| Consolidation | 1,815 | 36.7% / 1,148 | 98.1% / 34 | 99.4% / 10 |
| Edema | 925 | 26.7% / 678 | 94.7% / 49 | 97.4% / 24 |
| Emphysema | 1,093 | 65.7% / 375 | 92.9% / 78 | 97.0% / 33 |
| Fibrosis | 435 | 14.0% / 374 | 94.7% / 23 | 98.6% / 6 |
| Pleural Thickening | 1,143 | 33.8% / 757 | 92.7% / 83 | 96.9% / 36 |
| Hernia | 86 | 36.0% / 55 | 89.5% / 9 | 89.5% / 9 |

Sensitivity must be read with false positives and specificity. The companion JSON records both splits, 14 cutoff values for each policy, flagged fractions and all confusion counts. [Full audit](figures/closing-threshold-audit.json)
