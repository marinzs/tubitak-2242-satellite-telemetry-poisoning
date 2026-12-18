# ESA-ADB Dataset Sufficiency Assessment

*TÜBİTAK 2242 project: detecting slow poisoning attacks on satellite telemetry anomaly detectors. As of 18 December 2026.*

## Summary

Mission 1 of ESA-ADB alone is a large, reliably labelled dataset that is sufficient for this project. It contains about 775 million data points, 76 channels and 118 real anomalies verified by experts ([Kotowski et al., Table 1](https://data.mlr.press/assets/pdf/v03-23.pdf)).

- **The data is not shrinking:** starting with 3 channels is a methodological choice. Channels 44–46 belong to ESA's own official lightweight subset (channels 41–46).
- **Fits the attack scenario:** the benchmark splits training and test periods in time. Injecting a slow poisoning attack into the training period and measuring its effect in the test period maps directly onto this design.
- **Generalization:** Mission 2 is available in the same benchmark as a second mission, so the method can be re-tested there.
- **Better than the alternatives:** NASA SMAP/MSL channels are not synchronized and were scaled using the test set. The Mars Express Power Challenge has no anomaly labels.

The main risks are that anonymization limits physical interpretation and that small anomalies resemble noise. Both are covered under *Limitations and risks*.

## What ESA-ADB is

ESA-ADB is the European Space Agency's official dataset and evaluation framework for anomaly detection in satellite telemetry. It was produced in an 18-month project by Airbus Defence and Space, KP Labs and ESA's European Space Operations Centre (ESOC) ([GitHub README](https://github.com/kplabs-pl/ESA-ADB)). The data is openly available on [Zenodo](https://zenodo.org/records/12528696) under CC BY 3.0 IGO, and the paper was published in DMLR in 2026.

In plain terms: *telemetry* is the sensor readings a satellite sends to the ground (temperature, current, voltage, etc.). The readings of one sensor over time form a *channel*. A *telecommand* is a command sent from the ground to the satellite.

| Property | Mission 1 | Mission 2 | Mission 3 |
| --- | --- | --- | --- |
| Duration (anonymized timeline) | 14 years | 3.5 years | 8 years |
| Channels (target / non-target) | 76 (58 / 18) | 100 (47 / 53) | 48 (24 / 24) |
| Telecommands | 698 | 123 | 0 |
| Data points | 774,856,895 | 776,734,364 | 744,530,898 |
| Compressed size | 3.8 GB | 4.1 GB | 3.7 GB |
| Annotated events (total) | 200 | 644 | 586 |
| Anomalies | 118 | 31 | 8 |
| Rare nominal events | 78 | 613 | 25 |
| Communication gaps | 4 | 0 | 397 |
| Annotated points | 1.80% | 0.58% | 1.03% |
| In the benchmark? | Yes | Yes | No |

Source: [Kotowski et al., Table 1 and Section 2.2](https://data.mlr.press/assets/pdf/v03-23.pdf).

**Label quality.** Labels were created manually by spacecraft operations engineers and machine learning experts, then cross-verified with state-of-the-art algorithms ([README](https://github.com/kplabs-pl/ESA-ADB)). They distinguish three types: real anomalies, rare nominal events (unusual-looking but planned behaviour) and communication gaps. This tells the model that "not everything that looks odd is a fault".

**Telecommands.** Mission 1 has 698 telecommands, which lets our teammate relate command data to the signals. In SMAP/MSL, command information comes only as a one-hot summary ([telemanom README](https://github.com/khundman/telemanom)).

**Anonymization.** Mission, subsystem, channel and command names were renumbered in order of occurrence. The timeline was scaled by an undisclosed factor greater than 1 and shifted to start on 1 January 2000. Values were normalized to the 0–1 range per channel group (Appendix B.4).

**Sampling.** Channels are sampled at different, irregular rates. The benchmark resamples with forward fill, which uses only past data (Section 3.3).

## Why Mission 1 alone is sufficient

Mission 1 is ESA-ADB's main benchmark mission, and the paper's experiments already split training and testing within a single mission. Training on one satellite's past and testing on the same satellite's future is the benchmark's own design.

**Official split (Section 2.3).** The mission is split in half along time: the first half is training, the second half is testing. For Mission 1 this gives 84 months of training data, of which the last 3 months are held out for validation. The test period is therefore about 7 years (half of 14 years, on the anonymized timeline). The paper also simulates different mission phases with shorter training periods.

Why split by time? A random split would let the model see the future. In real operations a model is trained on the past and monitors the future; a temporal split reproduces that.

**Volume.** Even the training half holds hundreds of millions of data points (about half of 774,856,895). That is more than enough for models such as LSTMs or autoencoders to learn normal behaviour.

**Fit for a poisoning study.** In a slow poisoning attack, the attacker adds small drifts to the training data over time so the model learns to treat them as normal. Measuring this needs exactly:

1. A long, clean training period (room to spread the attack slowly)
2. A separate test period (to compare poisoned and clean models)
3. Reliably labelled real anomalies (to see whether the poisoned model misses them)

Mission 1 provides all three.

**Choice of channels 44–46.** The paper defines channels 41–46 of Mission 1 as an official lightweight subset for researchers with limited resources, and states that these channels are affected in 59% of anomaly cases (Section 2.3). Our 3 channels are half of that subset; we can extend to 41–46 and later to all 58 target channels.

## Generalization check with Mission 2

Mission 2 is a ready second mission for answering "is the method specific to one satellite?". It ships in the same benchmark with the same file structure (labels.csv, anomaly_types.csv) and has an official preprocessing script ([README](https://github.com/kplabs-pl/ESA-ADB)).

Mission 2 differs clearly from Mission 1, which makes it a good test:

- Shorter: 3.5 years; 21 months of training data (Section 2.3)
- More channels: 100, but only 31 anomalies and 613 rare nominal events
- Official lightweight subset: channels 18–28

Plan: develop the method on Mission 1, then run it unchanged on the Mission 2 lightweight subset. Consistent results support a generalization claim; inconsistent results are a finding to report. The paper excludes Mission 3 from the benchmark (Appendix B.1); with 397 communication gaps against 8 anomalies, we will not use it either.

## Comparison with alternative datasets

The two most used open alternatives for satellite telemetry are NASA's SMAP/MSL data and ESA's Mars Express Power Challenge. Both are weaker than ESA-ADB for our research question.

| Criterion | ESA-ADB Mission 1 | NASA SMAP / MSL | Mars Express Power Challenge |
| --- | --- | --- | --- |
| Source | [Kotowski et al. 2026](https://data.mlr.press/assets/pdf/v03-23.pdf) | [Hundman et al. 2018](https://arxiv.org/abs/1802.04431), [telemanom](https://github.com/khundman/telemanom) | [ESA Kelvins](https://kelvins.esa.int/mars-express-power-challenge/challenge/) |
| Purpose | Anomaly detection | Anomaly detection | Power consumption forecasting |
| Channels | 76, on one shared timeline | 55 (SMAP) + 27 (MSL), each a separate fragment | 33 thermal power lines + context variables |
| Anomaly labels | 118 anomalies + 78 rare nominal events | 69 + 36 = 105 anomaly sequences | None |
| Multivariate use | Possible, channels synchronized | Channels not synchronized | Forecasting problem |
| Scaling | Benchmark standardizes using only nominal training points | Values pre-scaled to (-1, 1) by test-set min/max | — |
| Telecommands | 698, timestamped | One-hot summary | Subsystem command times (DMOP context file) |

**Problems with SMAP/MSL.**

- *Leakage from the test set:* the telemanom README states that values are scaled "according to the min/max in the test set". Test information was used in data preparation, which is data leakage. In a poisoning experiment, "what did the model see?" is central, so this is a serious issue for us.
- *Unsynchronized channels:* according to the ESA-ADB paper, each of the 82 channels is a separate fragment with no time alignment, so the data cannot be used as a multivariate dataset (Appendix B.6).
- *General benchmark critique:* [Wu and Keogh](https://arxiv.org/abs/2009.13807v5) argue that most popular anomaly benchmarks, including NASA's, are flawed and create an "illusion of progress". The ESA-ADB paper summarizes these flaws as triviality, unrealistic anomaly density, inconsistent ground truth and run-to-failure bias, and positions itself as a response.

**Problem with the Mars Express Power Challenge.** It is a forecasting competition: the target is the hourly average current of 33 thermal power lines. The ESA-ADB paper also notes that it has no anomaly annotations (Appendix B.6). Without labels we cannot measure whether poisoning makes the detector miss real faults.

## Why anonymized channels are not a problem

Although channel names and units are hidden, everything needed for machine learning is preserved. The paper states that anonymization does not affect data integrity and that algorithms produce the same results as on the original data (Section 2.1, Appendix B.4).

In plain terms: the model never asks "is this channel a temperature?". Only the pattern over time, relationships between channels and alignment with commands matter, and all of these are preserved:

- Synchronization and correlation between channels (e.g. 44–46 moving together)
- The relationship between telecommand times and telemetry
- Order and relative duration of events

Sharing real satellite data without anonymization is generally not possible; this is the price of an open dataset. SMAP/MSL is anonymized too ([telemanom README](https://github.com/khundman/telemanom)).

The only real loss for us is physical interpretation. We must justify "which sensor would a realistic attacker target?" through data behaviour, not physics. Because the timeline is scaled, "hours" and "days" in the data are not real durations.

## Our first exploration findings: channels 44–46

Our own first look confirmed that the data is readable and usable, and surfaced two modelling challenges early. Findings come from the raw ESA-Mission1 data (channel_44/45/46 and labels.csv), explored in Jupyter.

| Finding | What we saw | Meaning for the project |
| --- | --- | --- |
| Channels move together | 44, 45 and 46 change in the same direction at the same times | Cross-channel relationships can help detect poisoning, but the 3 channels carry very similar information |
| Baseline level | Values mostly around 0.8 (on the 0–1 scale); a large drop in mid-2009 | There is a clear "normal" reference for a slow-drift attack |
| Label count | 210 rows for channel 44 in labels.csv | One event can span several rows, so row count is not event count |
| Anomaly duration | Median ~7 minutes; 25% under 30 seconds (anonymized timeline) | Most anomalies are very short; window size must account for this |
| Zoom (2002-02-15) | Values between 0.79 and 0.81; a roughly hourly wave; unlabelled spikes outside the anomaly | Small anomalies cannot be told apart from noise by eye |
| Timestamps | labels.csv times are timezone-aware | Merging with channel data needs `dt.tz_localize(None)` |

Two notes:

- The hourly wave is not yet confirmed. It may be an orbital period, but since the timeline is scaled, an "hour" is not a real hour.
- Unlabelled spikes are not necessarily labelling errors. The dataset labels rare nominal events separately from anomalies; comparing these spikes with anomaly_types.csv is the next step.

## Limitations and risks

The dataset is sufficient, but the following limits should be stated openly in the report and addressed in the design.

| Risk | Why it matters | How we address it |
| --- | --- | --- |
| No physical meaning | What each channel measures is unknown; physical realism of the attack cannot be argued | Define attack magnitude relative to each channel's normal variance |
| Scaled time | "Minutes/hours" are not real durations | Report results in sample counts or anonymized time |
| Small anomalies resemble noise | Even a clean model may struggle; poisoning effects may be lost in noise | Establish a clean-model baseline score, then compare the poisoned model against it |
| Moderate anomaly count | 118 anomalies in Mission 1 is few for a fully supervised classifier | Semi-supervised approach as in the benchmark: learn normal behaviour, use labels only for evaluation |
| 3 channels are very similar | Low multivariate diversity | Once the method works, extend to the official subset (41–46), then to the 58 target channels |
| Irregular sampling and gaps | Preparation errors can distort results | Use the benchmark's official preprocessing scripts |
| A new benchmark | Published in 2024; used in fewer studies than SMAP/MSL | Compare against the paper's official baselines; the Kaggle competition offers further comparison |
| Full pipeline is heavy | The README recommends 64 GB RAM, an NVIDIA GPU and 512 GB of disk for all experiments | Use subsets rather than the full pipeline (see hardware note) |

Sources: [Kotowski et al.](https://data.mlr.press/assets/pdf/v03-23.pdf), [ESA-ADB README](https://github.com/kplabs-pl/ESA-ADB).

## Hardware note

No GPU is needed for data exploration; free cloud GPUs (Google Colab, Kaggle) are enough for model training.

- **Exploration and preprocessing:** reading, plotting and label-matching 3–6 channels runs on an ordinary computer, including a teammate's office PC without a GPU; we confirmed this ourselves.
- **Training:** models such as LSTMs or autoencoders can be trained on Colab's or Kaggle's free GPUs. Kaggle also hosts a [competition](https://www.kaggle.com/competitions/esa-adb-challenge) on ESA-ADB data.
- **Full benchmark:** the README's 64 GB RAM and GPU recommendation is for running all algorithms on all channels inside Docker; the first phase of our project does not need this.

## References

1. Kotowski, K., Haskamp, C., Andrzejewski, J., Ruszczak, B., Nalepa, J., Lakey, D., Collins, P., Martínez-Heras, J., De Canio, G. [European Space Agency Dataset and Benchmark for Real-World Anomaly Detection in Spacecraft Time Series](https://data.mlr.press/assets/pdf/v03-23.pdf). Journal of Data-centric Machine Learning Research (DMLR), 2026. Preprint: [arXiv:2406.17826](https://arxiv.org/abs/2406.17826).
2. [ESA Anomaly Dataset, version 1.0](https://zenodo.org/records/12528696). Zenodo, 25 June 2024. CC BY 3.0 IGO.
3. [kplabs-pl/ESA-ADB](https://github.com/kplabs-pl/ESA-ADB) GitHub repository and README.
4. Hundman, K. et al. [Detecting Spacecraft Anomalies Using LSTMs and Nonparametric Dynamic Thresholding](https://arxiv.org/abs/1802.04431). KDD 2018; data description: [khundman/telemanom](https://github.com/khundman/telemanom).
5. Wu, R., Keogh, E. [Current Time Series Anomaly Detection Benchmarks are Flawed and are Creating the Illusion of Progress](https://arxiv.org/abs/2009.13807v5). IEEE TKDE, 2021.
6. ESA. [Mars Express Power Challenge](https://kelvins.esa.int/mars-express-power-challenge/challenge/), Kelvins; [data description](https://kelvins.esa.int/mars-express-power-challenge/data).
7. [Spacecraft Anomaly Challenge on ESA dataset](https://www.kaggle.com/competitions/esa-adb-challenge), Kaggle.

Our own exploration findings come from an analysis of the raw ESA-Mission1 data on 18 December 2026.
