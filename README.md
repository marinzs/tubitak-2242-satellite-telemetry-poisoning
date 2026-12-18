# Detecting Slow Data Poisoning Attacks on Satellite Telemetry Anomaly Detectors

*TÜBİTAK 2242 student research project*

## About the project

Satellites continuously send sensor readings to the ground, such as temperatures, currents and voltages. This stream of data is called **telemetry**. Because a satellite produces far more telemetry than operators can watch by hand, machine learning models are increasingly used to flag unusual behaviour automatically. These **anomaly detectors** learn what "normal" looks like from historical data and raise an alarm when new data deviates from it.

This creates a security weakness. A detector is only as trustworthy as the data it was trained on. In a **slow (gradual) data poisoning attack**, an attacker makes small changes to the training data over a long period. No single change looks suspicious, but over time the model learns to accept abnormal behaviour as normal. The result is a detector that appears to work while missing the very faults or attacks it was built to catch.

The main goal of this project is to study this threat on real satellite data:

1. **Show the impact:** build a baseline anomaly detector, inject gradual poisoning into its training data, and measure how much its detection performance drops.
2. **Defend against it:** develop and evaluate a method that detects that the training data has been slowly poisoned.

We work with **ESA-ADB**, the European Space Agency's anomaly detection benchmark, which provides real, anonymized satellite telemetry with anomaly labels made by spacecraft operations experts.

## Reports

Each step of the project is documented in a separate report in the [`reports/`](reports/) folder. Newest first.

| Date | Step | Report | Summary |
| --- | --- | --- | --- |
| 2026-12-18 | 1. Data exploration | [Dataset sufficiency assessment](reports/2026-12-18-dataset-sufficiency-ESA-ADB.md) | Why ESA-ADB Mission 1 is sufficient for the project; first findings on channels 44–46 |

## Roadmap

| Step | Description | Status |
| --- | --- | --- |
| 1. Data exploration | Time period, sampling rate and gaps, anomaly types, telecommands, train/test split | In progress |
| 2. Baseline detector | Train an anomaly detector on normal data and measure its performance | Not started |
| 3. Poisoning attack | Inject gradual poisoning into the training data and show the drop in performance | Not started |
| 4. Poisoning detection | Develop and evaluate a method that detects the poisoning | Not started |

## Dataset

- **ESA-ADB, Mission 1 only.** Data: [Zenodo record 15237121](https://zenodo.org/records/15237121) (17 April 2025 version). Code: [github.com/kplabs-pl/ESA-ADB](https://github.com/kplabs-pl/ESA-ADB).
- Mission 1 has about 775 million data points, 76 channels, 698 telecommands and 118 expert-labelled anomalies.
- Training and testing are both done within Mission 1. Mission 2 is optional, for a later generalization check.
- We start with **channels 44, 45 and 46**, which are part of ESA's official lightweight subset (channels 41–46).
- Timestamps in ESA-ADB are anonymized and scaled, so time periods in the data do not necessarily match real hours or days.

## Team

| Member | Background | Focus |
| --- | --- | --- |
| Selenay | Cyber security | Metadata and anomaly labels |
| Teammate 2 | Computer engineering | Channels 44–46 (signal data) |
| Teammate 3 | Cyber security | Telecommands |

## Adding a new report

1. Create a file in `reports/` named `YYYY-MM-DD-short-title.md`, using the template below.
2. Add a row to the top of the **Reports** table above.
3. Update the **Roadmap** status if a step has started or finished.

```markdown
# <Report title>

*Date: YYYY-MM-DD · Roadmap step: N · Author: <name>*

## Goal of this step

## What was done

## Findings

## Open questions / problems

## Next steps
```
