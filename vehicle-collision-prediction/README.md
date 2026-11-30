# A Hybrid Deep-Learning Framework for Real-Time Vehicle Collision Prediction

 [Read the paper (PDF)](paper.pdf)

## Summary

Real-time collision prediction is a layered problem: perception, motion estimation, risk assessment, prediction, and warning delivery. Existing studies usually optimize one layer and assume the others are solved. This paper compares five representative approaches and proposes a hybrid five-layer architecture that combines their strengths.

**Compared approaches**
1. CNN-based rear-end collision prediction (Wang et al.)
2. MLP-based rear-end collision warning (Lee & Yeo)
3. Multi-input CNN with vehicle-by-vehicle data (Basso et al.)
4. Integrated scenario-based and data-driven framework (Lee, Song & Shin)
5. YOLOv8-based vehicle detection in fog (Raza et al.)

## Proposed architecture

| Layer | Role | Key technique |
|---|---|---|
| 0 | Data construction and imbalance handling | DCGAN and genetic-theory-based augmentation, session-wise splits |
| 1 | All-weather perception | YOLOv8n / YOLOv8s |
| 2 | Tracking and motion estimation | Kalman filter |
| 3 | Threat assessment | Simplified Bird's-Eye View (SBEV), time-to-collision |
| 4 | Ensemble collision prediction | RCPM-style CNN, multi-input CNN, MCWA-style MLP, fused with threat score |
| 5 | Edge deployment and warnings | TensorFlow Lite, visual/audio/haptic alerts |

## Evaluation protocol

The paper defines labels, datasets (NGSIM US-101, highD), metrics (PR-AUC, warning lead time, false alarms per hour, ECE), six baselines, an ablation plan, and four testable hypotheses (H1–H4).

## Important note

The five source studies use different datasets and settings, so this paper is a **system design and validation blueprint, not a claim of measured performance**. Implementation and experiments are future work.

## Keywords

collision prediction, deep learning, intelligent transportation systems, vehicle trajectory, ADAS, object detection, class imbalance, edge computing

## Cite

See [`CITATION.cff`](../CITATION.cff) in the repository root.
