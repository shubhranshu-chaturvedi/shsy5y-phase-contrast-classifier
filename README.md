# SH-SY5Y phase-contrast classifier

## What this project does, in plain words

Cells in a dish look a little different under the microscope after they are given a drug. This project teaches a computer program to look at a microscope photo of nerve-like cells (a lab cell line called SH-SY5Y) and say whether the cells were treated with a drug or not.

Two drugs are tested, each against untreated cells:

- retinoic acid (RetAc), a standard drug that makes these cells grow long thin arms
- rosmarinic acid (RosAc), a plant compound

It is a learning project. It is not a validated method, and it says nothing new about the biology of these drugs.

## How it works

1. **The photos.** 547 microscope photos from a public dataset (see Data below). Each photo has a label: untreated, RetAc or RosAc.
2. **Cut into small squares.** Each photo is turned to grey, made half size and cut into 20 small squares ("tiles"). Squares that are almost empty or have strange lighting are thrown away.
3. **Learning.** The program is shown many labelled squares and slowly learns what treated and untreated cells tend to look like. This is called training. It is like a student working through solved examples.
4. **Testing.** Then it is tested on photos it has never seen. This part matters most. A good test must feel like a real exam, not like a practice question the student has already seen.
5. **One answer per photo.** Each square gets a score, and the score of a photo is the average of its squares.

### Why the test is done this way

The photos were taken on different days ("imaging sessions"). Photos from the same day look alike, and the drug is also mixed up with the day. If I picked test photos at random, the program could just recognise the day and look like a genius. So I always leave one whole day out. The program trains on the other days and is tested on the day it has never seen. I repeat this for every day. This is called leave-one-session-out.

There is no separate "validation" set. The simple models have fixed settings I chose before looking at any result. The one choice made by looking at data is the contrast filter (keep squares that are neither almost empty nor too bright and dark): I picked those cut-offs by eye from example squares, not from test scores. For the improved model (below) settings were chosen only from the training days, never from the test day.

### The three programs compared

1. **Baseline.** 7 simple numbers per square (average brightness, how much the brightness varies, how sharp the edges are and so on) and a basic statistical model. No learning of shapes.
2. **Small network built from scratch.** A small neural network (about 61,000 settings) that learns by itself what to look for. Trained for 6 rounds on a normal CPU.
3. **Pretrained network (ResNet18).** A network that already learned from millions of everyday photos. I do not train it. I only use it to describe each square with 512 numbers, then use the same basic statistical model as in the baseline.

### How to read the scores

- **AUC** tells how well the program puts treated photos above untreated ones. 1.0 is perfect. 0.5 is a coin toss.
- **Balanced accuracy** is the share of photos called correctly when the program has to say yes or no at a fixed cut-off, averaged over treated and untreated photos. 0.5 is a coin toss.

## Data

SH-SY5Y phase-contrast photos from Zenodo record 19634700 (Yordanov and Hristova, CC BY 4.0): 547 photos of 2592 x 1936 pixels with a table describing each one. The photos are **not** in this repo. Notebook 01 downloads them from Zenodo.

The same group has its own handmade analysis tool for these photos (YordanovLab/PhaseContrastNeuriteAnalyzer). I did not use it. This repo only asks a classification question.

The idea of telling stages apart in phase-contrast photos with a small network comes from papers such as Marzec-Schmidt et al. 2023 (stem cells to liver cells). Here I use a different cell line, a different label and a different way of testing.

## Results

Each row is one test day (all photos of that day were unseen). Numbers are per photo.

### RetAc vs untreated

| Test day | Baseline AUC | Small network AUC | Small network bal. acc. | ResNet AUC | ResNet bal. acc. |
|---|---|---|---|---|---|
| 1.08 | 0.64 | 0.88 | 0.50 | 0.94 | 0.83 |
| 25.07 | 0.77 | 0.79 | 0.67 | 0.86 | 0.80 |
| 28.07 | 0.68 | 0.93 | 0.58 | 0.95 | 0.82 |
| 4.08 | 0.77 | 0.95 | 0.55 | 0.91 | 0.87 |
| mean | 0.71 | 0.89 | 0.58 | 0.92 | 0.83 |

### RosAc vs untreated

| Test day | Baseline AUC | Small network AUC | Small network bal. acc. | ResNet AUC | ResNet bal. acc. |
|---|---|---|---|---|---|
| 1.08 | 0.43 | 0.86 | 0.55 | 0.90 | 0.75 |
| 25.07 | 0.78 | 0.84 | 0.71 | 1.00 | 0.83 |
| 28.07 | 0.46 | 0.94 | 0.87 | 0.95 | 0.81 |
| 29.07 | 0.26 | 0.83 | 0.50 | 0.82 | 0.68 |
| 4.08 | 0.50 | 0.73 | 0.62 | 0.67 | 0.63 |
| mean | 0.48 | 0.84 | 0.65 | 0.87 | 0.74 |

What I see:

- The two network models rank photos better than the simple baseline in almost every test day. For RosAc the baseline is no better than a coin toss.
- The pretrained network is a bit better than my small one, and its yes/no answers carry over to new days much better. The small network orders photos well, but its yes/no cut-off does not carry over.
- Day 4.08 is the hardest for RosAc. Day 25.07 has only 9 untreated photos, so its 1.00 is not very reliable.

### A better setting for the pretrained network

For each test day I let the program pick two things using only the other days: (a) use the features as they are, or first centre them inside each day (this removes a day-to-day shift in appearance and does not use any labels), and (b) how strongly the model is held back from over-fitting. The test day is never used to choose.

RetAc vs untreated

| Test day | AUC | Balanced accuracy |
|---|---|---|
| 1.08 | 0.96 | 0.86 |
| 25.07 | 0.86 | 0.80 |
| 28.07 | 0.96 | 0.90 |
| 4.08 | 0.93 | 0.88 |
| mean | 0.93 | 0.86 |

RosAc vs untreated

| Test day | AUC | Balanced accuracy |
|---|---|---|
| 1.08 | 0.87 | 0.78 |
| 25.07 | 1.00 | 0.90 |
| 28.07 | 0.92 | 0.84 |
| 29.07 | 0.92 | 0.82 |
| 4.08 | 0.66 | 0.63 |
| mean | 0.87 | 0.80 |

Compared with the plain pretrained network, the ranking (AUC) is almost the same. The yes/no answers improve (RetAc 0.83 to 0.86, RosAc 0.74 to 0.80). This is a small gain and may be within the noise of only 4 to 5 test days. Averaging it with the small network adds almost nothing (mean AUC 0.94 and 0.88).

## Is it just crowding, or the serum / PMA setting?

In this dataset the drug is mixed up with other things: how much serum was in the dish (1% or 10%), whether a second chemical (PMA) was added, the dose, and the day. Two simple checks:

1. **Crowding only.** A model that sees only 3 or 4 numbers about how crowded and contrasty a photo is (no cell shapes). Mean AUC was 0.68 for RetAc and 0.51 for RosAc (a coin toss). So crowding alone does not explain the results, although it carries a little signal for RetAc.
2. **Matched groups.** The scores of the improved pretrained network again, but only comparing treated and untreated photos from the same day, the same serum % and the same PMA setting:

| | pretrained network | crowding only |
|---|---|---|
| RetAc, mean of 4 groups | 0.93 | 0.75 |
| RosAc, mean of 5 groups | 0.84 | 0.52 |

The pretrained network keeps its advantage. The weakest group is RosAc on day 4.08 (AUC 0.58).

These checks do not remove every mix-up. Dose and day are still not matched. My crowding measure is crude (it comes from image contrast, not from counting cells). Each drug condition appears in only 1 or 2 test days, so the model may be partly learning how a particular day looks.

The group that made the dataset also reports (Yordanov, Hristova and Tzankova, Pharmacia 73:e200113, 2026) that retinoic acid lengthens the cells' arms mainly at 1% serum and that their own arm measurements separate treatments only modestly per photo. Their measure is different from mine, so the numbers cannot be compared directly. It is still a reason to treat my scores with care.

## "Not sure" check (conformal prediction)

Conformal prediction is a way for a program to say "I am not sure" instead of forcing an answer. I tried it on the small network scores, with a goal of being right 90% of the time on the answers it gives.

It reached only 75% (RetAc) and 79% (RosAc) on average. In some days it failed badly: RetAc on 28.07 reached 44% and RosAc on 29.07 only 30%, where the program was confidently wrong. The method needs old and new photos to look alike, and photos from different days do not. So the "not sure" flag cannot be trusted from one day to another in this data. I did not run it on the pretrained network scores.

## Limits

- Only one training run for the small network and 4 to 5 test days. Numbers jump around from day to day, so the averages are rough.
- The drug is mixed up with day, serum, PMA and dose. A high score may partly come from these and not from the drug itself.
- Some days have very few untreated photos (9 on day 25.07).
- Photos are made half size, so fine detail of thin arms is partly lost.
- The pretrained network learned from everyday photos, not cells. I only use it to describe squares.
- No test on a different dataset.

## Before you start

- You need a Google account and about 6 GB or more of free space on Google Drive. The photo download alone is about 5.8 GB.
- Notebook 01 (download and tiling) takes a long time on a free Colab runtime. I did not time a full first run of it from scratch.
- Notebook 02 takes about 2 hours.
- Colab asks for permission to open your Drive. Only you can allow that.
- Colab can disconnect when the browser tab sleeps. Keep the tab open and the computer awake until a notebook has finished.
- The small network can give slightly different numbers on another run, so expect small differences from the tables above.

## Files

- 01_load_and_look.ipynb: downloads the data, reads the table, shrinks and tiles the photos
- 02_tiles_baseline_cnn.ipynb: the three programs, the better setting, the crowding and matched-group checks, and the "not sure" check
- requirements.txt: the library versions I used on the Colab CPU runtime

The notebooks are for Google Colab. Run notebook 01 first, then notebook 02, and run the cells in order. Notebook 01 saves the tiles and the metadata table to a private Google Drive folder and notebook 02 reads them from there. Notebook 02 takes about 2 hours on a free CPU runtime, mostly because the small network is trained again for every test day. It needs Python with numpy, pandas, scikit-learn, scipy, matplotlib, torch, torchvision and tqdm (all available on Colab). The versions I used are in requirements.txt.

## Data credit

Yordanov and Hristova, SH-SY5Y phase-contrast dataset, Zenodo 19634700, CC BY 4.0.

## Licence

MIT (code only).
