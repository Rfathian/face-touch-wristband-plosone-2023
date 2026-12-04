# Face-touch monitoring with an instrumented wristband

<p align="center"><img src="figures/fig1_wrist_imu.jpg" width="560" alt="IMU worn on the wrist and its coordinate system"></p>
<p align="center"><sub><i>The wrist-worn IMU and its axes. Figure 1 of the paper (CC BY 4.0).</i></sub></p>

[![DOI](https://img.shields.io/badge/DOI-10.1371%2Fjournal.pone.0281778-blue)](https://doi.org/10.1371/journal.pone.0281778)
[![PubMed](https://img.shields.io/badge/PubMed-36800355-blue)](https://pubmed.ncbi.nlm.nih.gov/36800355/)
![Open access](https://img.shields.io/badge/open%20access-CC%20BY%204.0-brightgreen)
![Method](https://img.shields.io/badge/method-DTW%20%2B%20k--NN-1baf7a)
![Sensor](https://img.shields.io/badge/sensor-1%20wrist%20IMU-eb6834)

**Fathian R, Phan S, Ho C, Rouhani H.** *Face touch monitoring using an instrumented wristband using dynamic time warping and k-nearest neighbours.* PLOS ONE 2023;18(2):e0281778. [doi:10.1371/journal.pone.0281778](https://doi.org/10.1371/journal.pone.0281778) · [PubMed 36800355](https://pubmed.ncbi.nlm.nih.gov/36800355/) · [PMC9937467](https://pmc.ncbi.nlm.nih.gov/articles/PMC9937467/)

**Website:** [rfathian.github.io/face-touch-wristband-plosone-2023](https://rfathian.github.io/face-touch-wristband-plosone-2023/) · **All project pages:** [rfathian.github.io](https://rfathian.github.io/)

This repository is the project page for the paper: a summary, the published figures and the reported results. **It contains no code and no participant data.**

---

## The question

Touching the mouth, nose and eyes is a main route for respiratory infections such as COVID-19, and people do it about 23 times an hour without noticing. A habit you don't notice is hard to change, so the first step is to *measure* it.

The paper asks whether **one IMU on the wrist**, the sensor already in every smartwatch, can detect face touches and tell them apart from look-alike movements such as eating, drinking and scratching the head. It tests this in the lab and in everyday life.

## Participants and protocol

| | |
|---|---|
| Participants | 11 volunteers (6 male, 5 female; age 26 ± 3 y) |
| Sensor | GaitUp Physilog 5 on the dominant wrist, 3D acceleration and angular velocity at 128 Hz |
| Controlled trials | Six gestures, each repeated at least five times: face touching, handwashing, eating with utensils, drinking, scratching the head, reaching and picking up an object |
| Natural trials | 20 minutes of each participant's own routine, with occasional face touches logged on a sheet |
| Ethics | University of Alberta Research Ethics Board, Pro00102526 |

## Method

<p align="center"><img src="figures/fig4_flowchart.jpg" width="380" alt="Flowchart: trials, IMU readout and template, pre-processing, labelling and DTW scores, training and test sets, DTW-kNN classification, validation"></p>
<p align="center"><sub><i>The pipeline. Figure 4 of the paper (CC BY 4.0).</i></sub></p>

1. **Clean and align the signal.** A zero-lag 6th-order low-pass filter at 30 Hz removes skin artefacts. A rotation estimated from 10 s of quiet standing then expresses acceleration and angular velocity in a vertically aligned frame, so it does not matter exactly how the band sits on the wrist.
2. **Label the touches.** The touches are taken from the logs, refined to the movement itself: the period between the peaks of resultant angular velocity around its minimum.
3. **Compare with a template using dynamic time warping (DTW).** One clean face-touch repetition is the template. A 3-second window slides along the recording in 0.2 s steps, and each window gets a DTW distance to the template for each axis. DTW tolerates the same gesture being faster, slower or shifted. Signals are down-sampled to 32 Hz and quantised first, and FastDTW keeps the cost down.
4. **Build an 8-number fingerprint per instant:** three acceleration scores, three angular-velocity scores, and the mean of each group.
5. **Classify with k-nearest neighbours** (k = 3 to 21) into face touch, confounding gesture or other.
6. **Validate twice:** a 70/30 split of the pooled data, and leave-one-participant-out cross-validation (11 folds).

<p align="center"><img src="figures/fig2_acc_dtw.jpg" width="300" alt="Acceleration during one face touch: raw, vertically aligned, down-sampled and quantised, and the resulting DTW scores dropping during the touch"> <img src="figures/fig3_gyr_dtw.jpg" width="295" alt="Angular velocity during one face touch: raw, aligned, down-sampled and quantised, and the DTW scores"></p>
<p align="center"><sub><i>One face touch, from raw signal to DTW scores: acceleration (left) and angular velocity (right). The scores dip while the hand is at the face. Figures 2 and 3 of the paper (CC BY 4.0).</i></sub></p>

## Results

<p align="center"><img src="figures/fig_reported_results.png" width="900" alt="Sensitivity, precision and accuracy against k for controlled and natural trials under leave-one-participant-out validation"></p>
<p align="center"><sub><i>Aggregate values as reported in the paper (Table 2). Not recomputed here.</i></sub></p>

| Validation | Setting | Sensitivity | Precision | Accuracy |
|---|---|---|---|---|
| 70/30 split, k = 3 | Controlled | 91 % | 97 % | 85 % |
| 70/30 split, k = 3 | Natural (daily life) | 79 % | 92 % | 79 % |
| Leave-one-participant-out, mean over k = 3–21 | Controlled | 82 % | 91 % | 85 % |
| Leave-one-participant-out, mean over k = 3–21 | Natural (daily life) | 86 % | 95 % | 86 % |

- **Few false alarms.** In the controlled trials the false-positive rate was 0–1 %, and precision stayed above 90 % for most k. That matters for a wearable people would actually keep on.
- **Works on new people.** Under leave-one-participant-out validation, accuracy was 80–88 % in the lab and 77–95 % in daily life.
- **Small k is best.** The paper recommends k = 3 or 5. Larger neighbourhoods blur the distinction and cost sensitivity, especially in daily life.

## Why it matters

- **A smartwatch could do it.** A wrist IMU is already on millions of wrists, so no extra hardware is needed.
- **Tested in real life, not only in the lab.** The natural trials let participants follow their own routine.
- **A template, not a big model.** One recorded gesture plus DTW and a k-nearest-neighbour vote gives an interpretable detector that is easy to personalise.

## Limitations (stated in the paper)

- **One hand only.** Data came from the dominant hand only.
- **Feedback untested.** Whether alerts actually change the habit was not studied.
- **Small sample.** A larger sample and a richer protocol are needed.
- **Not yet real time.** DTW is computationally heavy, so real-time use still has to be shown.
- **Unbalanced training data.** Face touches are rare among all instants.
- **Approximate labels in daily life.** In the natural trials the timing labels come from a self-report log.

## Data and ethics

University of Alberta Research Ethics Board, Pro00102526. The data cannot be shared publicly because of ethics restrictions. They are available on request from the University of Alberta Research Ethics Office and Dr. Hossein Rouhani, for researchers who meet the criteria for access to confidential data.

## Earlier versions

- Fathian R, Phan S, Ho C, Rouhani H. A wearable sensor to detect face touch and prevent spread of infection. CSME International Congress, Edmonton, 2022. [doi:10.7939/r3-6mgq-zh93](https://doi.org/10.7939/r3-6mgq-zh93)

## Citation

```bibtex
@article{Fathian2023FaceTouch,
  author  = {Fathian, Ramin and Phan, Steven and Ho, Chester and Rouhani, Hossein},
  title   = {Face touch monitoring using an instrumented wristband using dynamic time warping and k-nearest neighbours},
  journal = {PLOS ONE},
  year    = {2023},
  volume  = {18},
  number  = {2},
  pages   = {e0281778},
  doi     = {10.1371/journal.pone.0281778}
}
```

## License

- **Text and the results chart:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Credit: Ramin Fathian, with a link to this page.
- **Figures 1–4:** from the article, © 2023 Fathian et al., published under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
