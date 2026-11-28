# Follow one chest X-ray prediction

A single frontal image goes through three scoring pipelines. The final model reports a score for each of 14 findings. The image below is a generated pattern and the scores came from the same model used for the reported benchmark.

![Synthetic chest X-ray, its resized input and four of the model's finding scores](examples/workflow.png)

## 1. Open the input

[The example image](examples/phantom.png) is a grayscale PNG. The experiment uses frontal radiographs. The model can report multiple findings for the same image, so it produces 14 separate scores.

## 2. Prepare and score the image

BioViL-T, ConvNeXt and CXR-CLIP all read the image at 384 × 384 pixels. BioViL-T combines a whole-image score with a branch that scores smaller areas. Each finding has three learned weights. Multiply each raw score, or **logit**, by its weight, then add the three contributions. The probability conversion and thresholds are fitted on validation.

| Effusion scorer | Raw logit | Weight | Contribution |
| --- | ---: | ---: | ---: |
| BioViL-T | −1.1499 | 0.2980 | −0.3426 |
| ConvNeXt with focal-loss fine-tuning | −1.6720 | 0.2297 | −0.3841 |
| CXR-CLIP at 384 pixels | −3.7864 | 0.4723 | −1.7884 |

The three contributions sum to **−2.5151**. After calibration, the score is **0.0387**. The validation threshold is **0.3007**, so the example returns `threshold_crossed: false`. [All 14 scores](examples/highres-finding-weighted-ensemble.json) · [Component and calibration trace](examples/highres-finding-weighted-trace.json) · [Where blur changed the ensemble score](WHERE-THE-MODEL-LOOKS.md)

## 3. Run and check the example

Use `$p`, `$experiment`, `$search`, and `$hf` from the [three-model workflow](RESEARCH.md#reproduce-the-selected-three-model-ensemble) and `$highResRank` from the [384-pixel comparison](RESEARCH.md#adapt-cxr-clip-to-384-pixel-images). Run the commands below from the repository root.

```powershell
& $p -m medimage.auc_predict --selection "$highResRank/selection.json" --work $experiment `
    --previous $search --original artifacts --weights $hf --image examples/phantom.png `
    --output "$highResRank/phantom.json" --trace "$highResRank/phantom-trace.json"
& $p -m medimage.workflow_figure chest --examples examples `
    --trace "$highResRank/phantom-trace.json" --output "$highResRank/phantom-workflow.png"
```

Open the output and compare two findings. Each has its own threshold. Check that there are exactly 14 entries and that every calibrated score lies between 0 and 1. Freshly trained weights can produce different values.

### Add the evidence from other findings

The models still read the same pixels and produce the same raw scores. The additional step adjusts each finding using the other finding scores and the three models' disagreement. For the first image, it adds **−0.1485** to the effusion logit before applying the new calibration. The trace records the original and adjusted score so you can follow this change.

| Generated image | Per-finding blend | Blend with finding context |
| --- | ---: | ---: |
| Original | 3.873% | 3.203% |
| A faint shadow added near the lung base | 4.005% | 3.273% |

The context model's validation threshold for this finding is **27.450%**. See the [original prediction](examples/context-phantom.json), the [edited prediction](examples/context-phantom-edited.json), or the [step-by-step trace](examples/context-phantom-trace.json).

Use `$contextEvaluation` from the [training commands](RESEARCH.md#test-evidence-from-the-other-findings). Run the same command on `examples/phantom-edited.png` and use a second output path to reproduce the edited-image row.

```powershell
& $p -m medimage.auc_predict --selection "$highResRank/selection.json" --work $experiment `
    --previous $search --original artifacts --weights $hf --image examples/phantom.png `
    --context-plan "$contextEvaluation/context-plan.json" --output "$contextEvaluation/phantom.json" `
    --trace "$contextEvaluation/phantom-trace.json"
```

## 4. Understand the test result

| What can go wrong | How the experiment addresses it |
| --- | --- |
| The same patient or image appears in both partitions | Group patients and connect groups linked by identical image pixels |
| Frequent findings dominate one overall score | Give each of the 14 findings equal weight in macro AUROC |
| A high validation score leads to a poor test choice | Freeze the selected ensemble and thresholds before scoring the official test |
| A rare finding can have high AUROC with many false positives | Report average precision and per-finding results as well |

The blend with finding context reached **0.83727 macro AUROC** and **0.32211 macro average precision** across 25,596 official test radiographs. AUROC describes ranking. Average precision reflects the tradeoff between finding positive examples and keeping predicted positives reliable. The labels were derived from radiology reports. [Full benchmark report](RESEARCH.md)
