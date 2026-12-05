by Tyler Wong

---

## Introduction

### The dataset

The [ExtraSensory dataset](http://extrasensory.ucsd.edu/) was collected by researchers at UC San Diego. 60 people ran an app on their own phones while going about their normal lives. Every minute, the app recorded the phone's sensors (accelerometer, gyroscope, microphone, GPS and more) for about 20 seconds and summarized each recording into features. People also tagged what they were doing and where they were, such as "sleeping", "in a car" or "at home". The researchers later checked the location tags, including "at home", against the phones' GPS coordinates and corrected them.

The dataset has **377,346 rows**, each one minute of one person's data, and 279 columns: 225 sensor features, 51 context labels, a timestamp, the way the minute's labels were entered, and an ID for the person.

### The question

> **Can a phone's audio and motion sensors tell whether someone is at home without using its location data?**

### Why it matters

Location is one of the most protected permissions on a phone: apps have to ask for it, and people can refuse or share only an approximate location. Motion sensors are different. On both Android and iOS, an app can read the accelerometer without asking, at least while it is open or running in the foreground. The microphone does need permission, but people often grant it, for example for calls or voice messages. If sound and motion reveal whether someone is home, then turning location off doesn't keep that private. The same signal could also let apps adapt to where someone is, such as silencing notifications at home, without tracking their location.

### Relevant columns

| Column | Description |
|:---|:---|
| `uuid` | Anonymous ID of the person (taken from the file name). |
| `timestamp` | When the minute was recorded, in Unix seconds (UTC). |
| `label:LOC_home` | Whether the person was at home: 1 = at home, 0 = not at home, missing = no information. It starts from the person's own "at home" tag, which the researchers then checked and fixed using absolute GPS coordinates (published as a separate download, not used here). |
| `label_source` | How the minute's labels were entered in the app. −1 means the person entered no labels for that minute; its location labels can still be filled in by the researchers. |
| `audio_properties:max_abs_value` | Peak loudness of the minute's audio recording. Its scale differs between two groups of phones: iPhone and Android. |
| `audio_naive:mfcc1:mean` | Average of the second MFCC over the recording. MFCCs summarize the shape of a sound's frequency content: what it sounds like rather than how loud it is. |
| `audio_naive:mfcc0:std` … `audio_naive:mfcc12:std` (13 columns) | How much each MFCC changes during the recording; high when the sound keeps changing. |
| `raw_acc:magnitude_stats:std` | Standard deviation of the phone's acceleration (in g) during the recording: near 0 when the phone lies still, larger when it is carried. |
| `location:*` (11 columns) | GPS summaries for the minute: number of valid GPS updates, altitude, speed, accuracy, and how far the position drifted. No coordinates. |
| `location_quick_features:*` (6 columns) | Quick movement summaries computed from GPS: spread and change in latitude and longitude, and how fast they changed. No coordinates. |

---

## Data Cleaning and Exploratory Data Analysis

### Data cleaning

Each cleaning step below follows from how the data was collected. The table shows how the data shrinks along the way; steps 5 to 9 change or add columns but keep every row.

| After step | Rows | People |
|:---|---:|---:|
| Raw data | 377,346 | 60 |
| 1. Keep minutes with a home value | 355,334 | 57 |
| 2. Keep minutes the person labeled | 294,475 | 57 |
| 3. Drop a person who never used the "at home" tag | 286,298 | 56 |
| 4. Drop a person whose accelerometer is faulty | 284,463 | 55 |

#### 1. Keep only minutes with a home value

`label:LOC_home` is missing when there is no information about home for that minute. A missing value is not the same as "away", so those rows can't be used to compare home and away. All of them come from 3 people who have no home values at all. I also keep only the columns relevant to the question.

#### 2. Keep only minutes the person labeled

When `label_source` is −1, the person entered no labels for that minute. According to the dataset's documentation, the researchers fixed the location labels "based on absolute location", and in these minutes that fix is the *only* source of the home value. The table shows the problem: in the 17,600 minutes the person didn't label and the phone had no GPS fix, the home value is 0 in all but 2. Those 0s mean "unknown", not "away".

| | Share at home (GPS fix) | Share at home (no GPS fix) | Minutes (GPS fix) | Minutes (no GPS fix) |
|:---|---:|---:|---:|---:|
| Labeled by the person | 0.49 | 0.38 | 246,509 | 47,966 |
| Not labeled by the person | 0.34 | 0.00 | 43,259 | 17,600 |

So I keep only minutes the person labeled, where the home value starts from their own tag. Leaving the others in would have counted thousands of unknown minutes as time away from home.

#### 3. Drop a person who never used the "at home" tag

The home value is 1 only when the person selects "at home". One person labeled 8,177 minutes but is at home in only 0.3% of them (red bar), far below everyone else; the next-lowest person is at 8.6%. They most likely never used the tag, so their 0s don't mean "away". I drop anyone below a 1% home share, a cutoff that sits in the wide gap and flags only this person.

<iframe src="assets/user_home_rate_flagged.html" width="650" height="420" frameborder="0"></iframe>

#### 4. Drop a person whose accelerometer is faulty

Gravity alone makes a phone's accelerometer read about 1 g, even when the phone is resting. One person's phone has a median reading of 0.335 g (red bar), while everyone else's median is between 0.91 and 1.05 g, so its motion readings can't be trusted. Motion is one of the two sensor groups this project studies, so I drop anyone with a median below 0.8 g, which flags only this person.

<iframe src="assets/user_acc_magnitude_flagged.html" width="650" height="420" frameborder="0"></iframe>

#### 5. Convert timestamps to San Diego time

`timestamp` is in Unix seconds (UTC). The study took place at UC San Diego, so I convert it to US/Pacific time, so that "night" means the participants' actual night. From it I add `hour`, `minute` and a `time_of_day` group: night (0–5), morning (6–11), afternoon (12–17) and evening (18–23).

#### 6. Replace GPS placeholder values with missing values

`location:num_valid_updates` counts the valid GPS coordinates the phone sent during the minute. When it is 0, no coordinates were sent, yet `location:diameter` is always exactly 0 and `location:log_diameter` always exactly −6.908. A distance can't be measured without coordinates, so these are placeholders, not measurements. I set them, and the 0 count itself, to missing. GPS is then missing whenever the minute has no usable coordinates (16.6% of minutes).

Missing GPS has two sources, recorded in a new `gps_status` column:

- **No location record** (34,571 minutes): the location columns were already empty in the raw data, for example when location services were turned off.
- **Coordinates withheld** (12,738 minutes): the study let each person choose a place to hide, and within 500 meters of it the app sent altitude, speed and quick location features but no coordinates. In 72% of these minutes the quick features show the latitude changing, so the phone did have a position; it just wasn't sent.

A diameter of 0 *with* coordinates is left alone, because it's real: the phone didn't move. The two sources behave differently, which matters in the missingness analysis below.

#### 7. Build the audio features

First, another placeholder. In 459 minutes, peak loudness is exactly −11.513, which is ln(0.00001), most likely the value an all-zero recording gets. 456 of them have no MFCC values either, so they are failed or silent recordings, not a quiet room. I set them to missing. Then I reduce the 15 audio columns to three features:

- **`loudness_z`**: peak loudness (`audio_properties:max_abs_value`), standardized *within each person*. The raw values sit on two scales, one for iPhones and one for Androids (see the loudness histogram below), so this turns them into "louder or quieter than usual for this person", which puts both kinds of phones on the same footing.
- **`sound_var`**: the 13 MFCC `std` columns, each standardized within each person, then averaged. These columns are strongly correlated (average \|r\| = 0.79), so one score summarizes them. It is high when the sound keeps changing during the recording.
- **`sound_char`**: `audio_naive:mfcc1:mean`, renamed. Of the 13 MFCC means, it has by far the largest gap between home and away minutes. It describes what the sound is like, not how loud it is.

#### 8. Build the motion features

- **`movement`**: `raw_acc:magnitude_stats:std`, renamed: near 0 when the phone lies still, larger when it is carried. It stands in for several similar accelerometer columns, whose rank correlations with it are 0.90 to 0.99.
- **`log_movement`**: log base 10 of `movement`, because the raw values are extremely right-skewed; used in plots and listed as an allowed model input.
- **`is_still`**: whether `movement` is below 0.005 g, a cutoff chosen from the movement histogram below.

#### 9. Keep a tidy DataFrame

I add a True/False `home` column and keep only the relevant columns: 44 in all. The first rows of the cleaned DataFrame, showing the columns used in the analysis (the other 30 are the raw columns behind these features and the remaining location columns):

| uuid                                 | datetime                  |   hour | time_of_day       | home   |   loudness_z |   sound_var |   sound_char |   movement |   log_movement | is_still   | gps_status   |   location:num_valid_updates |   location:diameter |
|:-------------------------------------|:--------------------------|-------:|:------------------|:-------|-------------:|------------:|-------------:|-----------:|---------------:|:-----------|:-------------|-----------------------------:|--------------------:|
| 00EABED2-271D-49D8-B599-1D4A09240601 | 2015-10-05 14:06:01-07:00 |     14 | afternoon (12-17) | False  |       0.1814 |      0.4034 |     -0.01281 |   0.003529 |         -2.452 | True       | GPS present  |                            4 |             10.1    |
| 00EABED2-271D-49D8-B599-1D4A09240601 | 2015-10-05 14:07:01-07:00 |     14 | afternoon (12-17) | False  |       0.2249 |      0.5354 |      1.294   |   0.004172 |         -2.38  | True       | GPS present  |                            7 |              9.612  |
| 00EABED2-271D-49D8-B599-1D4A09240601 | 2015-10-05 14:08:01-07:00 |     14 | afternoon (12-17) | False  |       0.299  |      0.7512 |      1.309   |   0.003667 |         -2.436 | True       | GPS present  |                            8 |              0.5682 |
| 00EABED2-271D-49D8-B599-1D4A09240601 | 2015-10-05 14:09:01-07:00 |     14 | afternoon (12-17) | False  |       0.2565 |      0.7343 |      0.1824  |   0.003541 |         -2.451 | True       | GPS present  |                            8 |              2.097  |
| 00EABED2-271D-49D8-B599-1D4A09240601 | 2015-10-05 14:10:31-07:00 |     14 | afternoon (12-17) | False  |       1.481  |      1.073  |      0.9084  |   0.03765  |         -1.424 | False      | GPS present  |                            8 |              5.015  |

### Univariate analysis

<iframe src="assets/hist_loudness_raw.html" width="650" height="420" frameborder="0"></iframe>

Raw peak loudness falls into two separate clusters: 31 people have typical values below 0 and 24 above 0, matching the dataset's iPhone and Android users. The difference comes from the phone, not the surroundings, which is why the analysis uses `loudness_z` instead. The spike at the far right is ln(32768), the largest value 16-bit audio can hold, so those recordings were louder than the phone could measure.

<iframe src="assets/hist_log_movement.html" width="650" height="420" frameborder="0"></iframe>

Most minutes have very little movement (median 0.003 g): there is a tall, narrow peak of minutes when the phone lies on a surface, then a long, flat tail of minutes when it was being carried. The bars drop sharply right after 0.005 g (dashed line), so that is the cutoff for `is_still`; 62.5% of minutes fall below it.

### Bivariate analysis

<iframe src="assets/box_loudness_z_by_home.html" width="650" height="420" frameborder="0"></iframe>

Phones are quieter at home: the median at-home minute is 0.52 standard deviations *below* that person's usual loudness, while the median away minute is 0.59 *above* it. The boxes overlap a lot, though, so many away minutes are quieter than many at-home minutes.

<iframe src="assets/bar_still_by_home.html" width="650" height="420" frameborder="0"></iframe>

The phone is lying still in 77% of at-home minutes, compared with 48% of away minutes. Stillness is common in both places (think of a phone on a desk at work or school), so it is more common at home but far from unique to it.

### Interesting aggregates

Being at home is strongly tied to the time of day, and so are sound and movement: nights are quiet, and phones lie still on nightstands. This table splits loudness and stillness by time of day *and* home vs. away, to see whether the home/away differences hold within each part of the day.

| Time of day | Share of minutes at home | Median `loudness_z`, away | Median `loudness_z`, at home | Share still, away | Share still, at home |
|:---|---:|---:|---:|---:|---:|
| night (0-5) | 0.77 | -1.02 | -0.97 | 0.86 | 0.91 |
| morning (6-11) | 0.42 | 0.60 | -0.60 | 0.44 | 0.76 |
| afternoon (12-17) | 0.27 | 0.62 | 0.09 | 0.47 | 0.65 |
| evening (18-23) | 0.53 | 0.86 | 0.00 | 0.38 | 0.68 |

**Time of day is a confounder.** People are home in 77% of night minutes but only 27% of afternoon minutes, and nights are quiet and still everywhere. At night, at-home and away minutes look almost the same (median loudness −0.97 vs. −1.02; still in 91% vs. 86% of minutes). The differences appear during the day: in the morning, the median at-home minute is 0.60 standard deviations quieter than usual while the median away minute is 0.60 louder, and the phone is still in 76% vs. 44% of minutes. So part of the overall "quiet and still means home" pattern comes from night, but within the daytime the differences remain clear. The hypothesis tests below check this by rerunning each test on daytime and night minutes separately.

---

## Assessment of Missingness

### NMAR analysis

I believe the person's own labels are **NMAR** (not missing at random), in particular their own answer to "were you at home?".

These are the 48 `label:` columns other than the `LOC_` labels, such as `label:SITTING` and `label:WITH_FRIENDS`, and they come only from the person's own reports. For the 55 people in the cleaned data, in 58,037 of the 342,500 minutes with a home value (17%), the person entered no labels at all (`label_source` = −1), and in those minutes every one of these columns is missing. Their own "at home" tag isn't published as a separate column, because `label:LOC_home` mixes it with the researchers' fix, but it is missing in exactly these minutes.

Whether someone stops to label a minute plausibly depends on what they are doing and where they are. At home, it's easy to pick up the phone and tap a few tags. In class, at work, driving or out with friends, it's easy to skip. So the chance that the answer is missing depends on the answer itself, which is what makes it NMAR.

**Evidence.** The person's own answer can't be seen in the minutes they didn't label, but the researchers' GPS-based home value can, in minutes with usable coordinates. By that value, 36% of the minutes people didn't label were at home, compared with 51% of the minutes they did label:

| Time of day | Share at home, labeled minutes | Share at home, unlabeled minutes |
|:---|---:|---:|
| night (0-5) | 0.82 | 0.62 |
| morning (6-11) | 0.44 | 0.27 |
| afternoon (12-17) | 0.27 | 0.20 |
| evening (18-23) | 0.56 | 0.43 |
| all | 0.51 | 0.36 |

The gap holds within every part of the day, so time of day doesn't explain it. It also holds within most people: of the 52 people with both kinds of minutes, labeled minutes are more often at home for 34, less often for 14, and equally often for 4. This is *consistent with* NMAR but doesn't prove it. The researchers' home value is itself built from location, so where the person was, which can be observed, explains at least part of the gap.

**Data that could make it MAR:** the phones' absolute GPS coordinates, which are published as a separate download (not used here). With each minute's location, whether a minute was labeled could be explained by where the person was, an observed column, instead of by the missing answer. Logs of when people opened the app, and of when they saw or ignored its labeling reminders, would help explain the rest.

### Missingness dependency

The column I study is **GPS**: `location:num_valid_updates` is missing whenever the minute has no usable GPS coordinates (cleaning step 6), which happens in 16.6% of minutes (47,309), and most other location columns are missing with it. My question asks whether audio and motion can stand in for location data, so it matters *when* location goes missing.

The missingness is very uneven. For the median person, GPS is missing in only 2.6% of minutes, and 5 people never lose it. Meanwhile, 10 people have it missing in more than half of their minutes, and they account for 71% of all GPS-missing minutes.

For each column below, I run a permutation test at the 0.05 significance level: I shuffle the "GPS missing" labels 1,000 times and recompute the test statistic each time. The p-value is the share of shuffles with a statistic at least as large as the observed one.

#### Being at home: GPS missingness depends on it

- **Null hypothesis:** GPS missingness doesn't depend on being at home. The share of at-home minutes is the same whether or not GPS is missing, and any difference in the sample is due to chance.
- **Alternative hypothesis:** the share of at-home minutes differs between minutes with and without GPS.
- **Test statistic:** the absolute difference in the share of minutes at home (GPS missing vs. GPS present).

<iframe src="assets/null_gps_missing_home.html" width="650" height="420" frameborder="0"></iframe>

None of the 1,000 shuffles came close to the observed difference of 0.129 (the largest was 0.009), so the p-value is at most 0.001 and I reject the null hypothesis: **GPS missingness depends on being at home**. When GPS is missing, only 37.7% of minutes are at home, compared with 50.6% when it is present. Put the other way, GPS is missing in 20.1% of away minutes but only 13.0% of at-home minutes.

The two sources of missing GPS from cleaning step 6 pull in opposite directions. Minutes with **no location record** at all are at home only 31% of the time, and 86% of them come from the 10 people who are missing GPS most of the time; one possible reason is that location was off for long stretches that included more time away. Minutes with **coordinates withheld** are at home 57% of the time, more than minutes with GPS present (51%), which fits the option to hide a chosen place: home is a natural place to hide.

This isn't only a difference between people: within the same person, GPS is missing more often away for 33 of the 55 people, and more often at home for 15. One caveat: 4 people have GPS missing in every one of their at-home minutes but not in every away minute, which is what hiding the home location would produce. They push *against* the overall result, so the conclusion stands.

#### Phone movement: GPS missingness depends on it

- **Null hypothesis:** the distribution of `movement` is the same whether or not GPS is missing.
- **Alternative hypothesis:** the distributions differ.
- **Test statistic:** the Kolmogorov-Smirnov (KS) statistic, the largest gap between the two groups' cumulative distributions. `movement` is extremely right-skewed, so a difference in means would mostly reflect a few minutes of heavy movement; the KS statistic compares the whole shape instead.

<iframe src="assets/kde_movement_by_gps_missing.html" width="650" height="420" frameborder="0"></iframe>

None of the 1,000 shuffles reached the observed KS statistic of 0.074 (the largest was 0.010), so the p-value is at most 0.001 and I reject the null hypothesis: **GPS missingness depends on phone movement**.

The difference isn't where I expected. The phone is still in about the same share of minutes either way (63.4% when GPS is missing vs. 62.3% when it's present), and the upper percentiles are close. The gap is inside the resting-phone peak: when GPS is missing, the median is 0.0035 g instead of 0.0029 g, and in the plot the GPS-missing peak sits a little to the right. This holds within 32 of the 48 people who have both kinds of minutes. The data don't say why, and the effect is small: it moves the resting peak by less than a thousandth of a g.

#### Minute of the hour: GPS missingness does not depend on it

- **Null hypothesis:** GPS missingness doesn't depend on the minute of the hour (0–59). The average minute is the same whether or not GPS is missing.
- **Alternative hypothesis:** the average minute differs.
- **Test statistic:** the absolute difference in the mean minute of the hour.

Nothing about GPS reception should depend on whether it's 2:05 or 2:35, so I expect no dependence. With this many minutes, even tiny real differences come out significant, so a column like this checks that the test doesn't flag everything.

<iframe src="assets/null_gps_missing_minute.html" width="650" height="420" frameborder="0"></iframe>

The p-value is 0.351, above 0.05, so I fail to reject the null hypothesis: **GPS missingness does not appear to depend on the minute of the hour**. The observed difference of 0.075 minutes (a mean of 29.42 with GPS missing vs. 29.49 with it present) sits well inside the shuffled differences.

#### Summary

- GPS is **not missing completely at random**. It is missing more often when people are away from home, mostly through minutes with no location record at all, and its missingness is also tied to phone movement. It does not appear to depend on the minute of the hour.
- For my question, this means location data is least complete away from home, which is when a stand-in for it would be most useful. Audio and motion, by contrast, are recorded in almost every minute: peak loudness is missing in 3,841 minutes, the MFCC columns in 5,055, and motion in 14.
- **A caveat on the p-values:** these tests shuffle single minutes, but minutes from the same person aren't independent, and GPS missingness is concentrated in a few people. So the p-values overstate how certain the results are. Still, each observed statistic is many times the largest shuffled one, and the home and movement results also hold within most people.

---

## Hypothesis Testing

I test two hypotheses, one for each sensor group in my question: loudness (audio) and stillness (motion). The exploratory analysis showed both differences pooled over everyone. Here I check whether they hold **within each person**, using the same test for both.

**Why a per-person test?** Minutes from the same person aren't independent: someone home for an evening contributes hundreds of similar minutes, and some people contribute far more minutes than others. Shuffling single minutes would make the result look far more certain than it is. So the person is the unit: for each person with at least 30 minutes both at home and away, I compute one difference *d* between their away and at-home minutes.

**How the test works.** If being home makes no systematic difference, each person's *d* was as likely to come out negative as positive. So each simulation flips a fair coin for each person, flips the sign of their *d* on heads, and recomputes the mean of *d*. Flipping the sign is the same as swapping that person's "home" and "away" labels. I run 10,000 simulations. The tests are one-sided, because the question is specifically whether phones are *quieter* and *more often still* at home.

### Test 1: are phones quieter at home?

- **Measure:** `loudness_z`, loudness standardized within each person, so both kinds of phones are on the same scale.
- **Per-person difference:** *d* = (mean `loudness_z` away) − (mean `loudness_z` at home). A positive *d* means that person's phone is quieter at home.
- **Null hypothesis:** being at home or away makes no systematic difference to a person's loudness. Each person's *d* is equally likely to be positive or negative, and any difference is due to chance.
- **Alternative hypothesis:** phones are quieter at home than away: the average *d* across people is greater than 0.
- **Test statistic:** the mean of *d* across people.
- **Significance level:** 0.05.

**Result.** 54 of the 55 people have enough minutes; one is left out because only 2 of their at-home minutes have audio. None of the 10,000 simulations reached the observed mean of 0.777 (the largest was 0.471), so the p-value is below 0.001 and I **reject the null hypothesis**. The data suggest that, for the same person, phones tend to be quieter at home than away: on average, a person's at-home minutes are 0.78 standard deviations quieter than their away minutes. This holds for 53 of the 54 people, and the one exception is close to 0 (*d* = −0.12).

<iframe src="assets/user_loudness_diffs.html" width="650" height="420" frameborder="0"></iframe>

This is observational data, so the test can't say *why*. Fewer people around, less traffic and the phone sitting in a quiet room are all plausible, but the data don't record what the sounds were.

**Time-of-day check.** People are mostly home at night, and nights are quiet everywhere, so part of the gap could come from night rather than from being home. Rerunning the test on daytime minutes only (6 am to midnight), the gap is smaller (mean *d* of 0.63 instead of 0.78) but still clear: all 54 people are quieter at home, and p < 0.001. On night minutes only (midnight to 6 am), just 30 people have enough minutes in both places; the mean *d* is 0.28, 18 of the 30 are quieter at home, and p = 0.003. So night explains part of the gap, but phones still tend to be quieter at home within both parts of the day.

### Test 2: is the phone still more often at home?

- **Measure:** `is_still`, whether the phone's movement was below 0.005 g in that minute.
- **Per-person difference:** *d* = (share of minutes still at home) − (share of minutes still away). A positive *d* means that person's phone is still more often at home.
- **Null hypothesis:** being at home or away makes no systematic difference to how often a person's phone is still. Each person's *d* is equally likely to be positive or negative, and any difference is due to chance.
- **Alternative hypothesis:** the phone is still more often at home than away: the average *d* across people is greater than 0.
- **Test statistic:** the mean of *d* across people.
- **Significance level:** 0.05.

**Result.** All 55 people have enough minutes. None of the 10,000 simulations reached the observed mean of 0.281 (the largest was 0.144), so the p-value is below 0.001 and I **reject the null hypothesis**. The data suggest that, for the same person, the phone tends to be lying still more often at home than away: on average, the share of still minutes is 28 percentage points higher at home. This holds for 52 of the 55 people, and the 3 exceptions are close to 0 (the lowest *d* is −0.07).

<iframe src="assets/user_still_diffs.html" width="650" height="420" frameborder="0"></iframe>

Again, this is observational data, so the test can't say *why*. A phone left on a table or nightstand at home, and carried in a pocket or bag while out, would produce this pattern.

**Time-of-day check.** On daytime minutes only, the gap is a little smaller (mean *d* of 0.25 instead of 0.28) but just as consistent: 52 of the 55 people, and p < 0.001. On night minutes only, it nearly disappears: among the 30 people with enough minutes, the mean *d* is 0.06, 16 of the 30 are still more often at home, and p = 0.065, above 0.05, so I fail to reject the null hypothesis for night minutes. At night the phone lies still almost everywhere (in 91% of at-home and 86% of away night minutes), so stillness says little about where someone is.

### Summary

- **Loudness (audio):** for the same person, phones tend to be quieter at home: a mean gap of 0.78 standard deviations, in 53 of 54 people, p < 0.001. The gap holds in the daytime and, more weakly, at night.
- **Stillness (motion):** for the same person, the phone tends to be still more often at home: 28 percentage points on average, in 52 of 55 people, p < 0.001. The gap holds in the daytime but not clearly at night.

---

## Framing a Prediction Problem

### Prediction problem

> **Can one minute of a phone's audio and motion readings tell whether its owner is at home during that minute?**

- **Type:** binary classification. Each minute is either at home or away.
- **Response variable:** `home` (True/False), built during cleaning from `label:LOC_home`. I chose it because it is exactly the question from the introduction: the hypothesis tests showed that phones tend to be quieter and more often still at home *on average*, and a classifier asks whether that is enough to tell, minute by minute.
- **Inputs:** only that minute's audio and motion columns.
- **Scored on new people:** the classifier is tested on people it never saw during training, the way it would be used on a new person's phone.

Location columns are not inputs. My question asks whether audio and motion can tell *without* location, and the home value itself was partly fixed using location, so location inputs would answer a different question.

### What is known at the time of prediction

The prediction for a minute is made right after the phone finishes that minute's recording. At that point the phone knows that minute's audio and motion summaries, and its owner's *earlier* sensor readings, which it collects on its own without asking the person anything. It does **not** know any of the person's labels (including other `label:` columns such as `label:SLEEPING`), anything from later minutes, or anything computed from them.

| Columns in the cleaned data | Input? | Why |
|:---|:---|:---|
| `audio_properties:max_abs_value` | Yes | Peak loudness of this minute's recording |
| `audio_naive:mfcc0:std` … `audio_naive:mfcc12:std` (13 columns) | Yes | How much the sound changed during this minute's recording |
| `sound_char` | Yes | MFCC 1 mean of this minute's recording (see the check below) |
| `movement`, `log_movement`, `is_still` | Yes | Built from this minute's accelerometer reading alone; the stillness cutoff was read off the movement histogram, without the home labels |
| `loudness_z`, `sound_var` | No, not as built during cleaning | They are standardized with each person's mean and standard deviation over *all* of that person's minutes, including later ones |
| `gps_status` and the `location` columns | No | The question asks whether audio and motion can tell without location |
| `hour`, `minute`, `time_of_day` | No | Known at prediction time, but left out so the question stays "can audio and motion alone tell?" |
| `uuid`, `datetime` | No | Only used to identify people and put their minutes in order |
| `home` | Response | What is being predicted |

That leaves 18 input columns. During cleaning, I picked `sound_char` because it had the largest home/away gap of the 13 MFCC means, measured on everyone, including the people who are now in the test set. Redoing that comparison on the training people only, MFCC 1 still has by far the largest gap (0.70 standard deviations, vs. 0.21 for the next ones), so the choice doesn't depend on the test people.

### Train and test sets: new people

Splitting the minutes at random would not test the classifier on new people. Each person's minutes would land on both sides, and back-to-back minutes are close to copies of each other: 97.6% of back-to-back minutes from the same person have the same home value. A test minute would usually have a neighbor in the training set with the same answer, so the test accuracy would look better than it would be for a new person.

Instead, I split the 55 *people*: 20% of them go into the test set with all of their minutes. The split is stratified by phone type, since iPhones and Android phones record loudness on different scales (see the loudness histogram), so both kinds are in both sets in about the same proportions.

| Set | People | iPhone | Android | Minutes | Share at home | Share at home, per person |
|:---|---:|---:|---:|---:|---:|:---|
| Train | 44 | 25 | 19 | 220,988 | 47.8% | 9% to 92% |
| Test | 11 | 6 | 5 | 63,475 | 51.0% | 14% to 83% |

### Metric: accuracy

I evaluate the classifier with **accuracy**, the share of test minutes it labels correctly.

- **The two classes are close to balanced.** 47.8% of training minutes are at home, so accuracy isn't dominated by one class the way it would be if, say, 95% of minutes were away.
- **Both mistakes cost the same.** Calling a home minute "away" is as wrong as calling an away minute "home"; nothing in the question makes one worse.
- **Why not F1 score?** It only looks at the class chosen as "positive" (say, at home), ignores away minutes that are correctly called away, and changes if the other class is made positive. Neither class matters more here, so there's no reason to favor one.
- **Why not balanced accuracy?** It mainly helps when one class is rare. Its one advantage here is that any constant guess scores exactly 50% on it, while a constant guess's *accuracy* moves with the home share of whichever people are being scored. I still use accuracy, because the question is about the share of minutes the phone gets right, and to handle the moving reference I report the constant guesses next to every accuracy.

These constant guesses are the reference points any real model has to beat:

| Always guess | Majority in the training set? | Test accuracy |
|:---|:---|---:|
| Away | Yes | 49.0% |
| At home | No | 51.0% |

Always guessing the training majority, "away", is right in only 49.0% of test minutes, because the test people happen to be home a bit more often than the training people. Either way, a constant guess gets about half the minutes right. With only 11 test people, an accuracy a few points away from these could come from which people happen to be in the test set, so a model has to beat them by more than that to show it has learned something from audio and motion.

---

## Baseline Model

### The model

My baseline is a **logistic regression** that predicts `home` for each minute from two columns of the original dataset, one for each sensor group in my question:

| Feature | Column in the dataset | Type |
|:---|:---|:---|
| Peak loudness of the minute's recording | `audio_properties:max_abs_value` | Quantitative |
| Movement: standard deviation of the phone's acceleration | `raw_acc:magnitude_stats:std` (`movement` after cleaning) | Quantitative |

- **2 quantitative, 0 ordinal, 0 nominal features.** Both are numbers, so no categorical encoding is needed.
- **Missing values:** peak loudness is missing in 1.35% of minutes and movement in 14 minutes. A `SimpleImputer` fills them in with the median of the training minutes.
- **Scaling:** a `StandardScaler` puts both features in standard deviations.
- **One pipeline:** a `ColumnTransformer` that keeps only these two columns, the imputer, the scaler and the model are all steps of one sklearn `Pipeline`, fit on the 44 training people only. So the medians and standard deviations also come from the training people.
- **Checking how it generalizes:** I report accuracy on the training people; cross-validated accuracy on the training people, using 5 folds that each hold out whole people and are stratified by phone type like the test split; and accuracy on the 11 test people the model never saw.

### Performance

| | Accuracy |
|:---|---:|
| Baseline, training people | 60.0% |
| Baseline, cross-validated (mean of 5 folds) | 61.0% |
| Always the majority, same 5 folds (mean) | 52.7% |
| **Baseline, test people** | **50.8%** |
| Always "at home", test people | 51.0% |
| Always "away", test people | 49.0% |

On the training people, the baseline beats the constant guess in all 5 folds, by 4 to 11 points, and its training accuracy (60.0%) is about the same as its cross-validated accuracy (61.0%), so it isn't overfitting. But on the 11 new test people it drops to 50.8%.

<iframe src="assets/baseline_confusion.html" width="650" height="420" frameborder="0"></iframe>

The confusion matrix shows the baseline calls about 40% of test minutes "at home" whether or not the person is actually home. Overall it says "at home" for 41.0% of test minutes, when 51.0% actually are.

### Is the baseline good?

**No.** On new people, it can't be told apart from a constant guess: its test accuracy of 50.8% sits between always guessing "away" (49.0%) and always guessing "at home" (51.0%). Resampling the 11 test people with replacement 1,000 times gives a middle 95% range of 41.3% to 58.8% (standard deviation 4.7 points).

**It mostly predicts the kind of phone, not home or away.** The loudness histogram showed that iPhones and Android phones record peak loudness on different scales, so I broke the predictions down by phone:

| | iPhone | Android |
|:---|---:|---:|
| Training people | 25 | 19 |
| Test people | 6 | 5 |
| Median peak loudness (training) | -2.49 | 8.91 |
| Share at home (training) | 49.3% | 45.4% |
| Share at home (test) | 43.6% | 59.7% |
| Share predicted at home (test) | 74.5% | 1.3% |

The baseline calls 74.5% of iPhone test minutes "at home" but only 1.3% of Android test minutes, and 85.6% of its test predictions match the rule "iPhone means at home, Android means away". With a single loudness coefficient for two loudness scales, the coefficient mostly separates the two kinds of phones.

- **That rule happened to work on the training people and fails on the test people.** In the training set, iPhone users are home a bit more often than Android users (49.3% vs. 45.4%); among the test people it's the other way around (43.6% vs. 59.7%). That flip likely explains the drop from 61.0% to 50.8%.
- **The coefficients point the same way as the hypothesis tests, but their sizes can't be compared.** Both are negative: louder minutes (−0.24 per standard deviation) and more movement (−0.99) make "at home" less likely. But the hypothesis tests compared minutes *within* each person, while the loudness coefficient here is pooled over two phone scales, so its size mostly reflects the gap between the phones.
- **Movement is extremely skewed.** The median minute has about 0.003 g of movement, while about 1% of minutes are above 0.5 g, so a linear model on raw movement mostly reacts to the few minutes with a lot of movement. The difference between a phone lying still and one moving a little gets almost no weight, even though the phone is still in 77% of at-home minutes but only 48% of away minutes.
- **Missing loudness is filled in with a value typical of neither phone.** The imputer uses −0.43, the median over both scales: louder than a typical iPhone minute and much quieter than a typical Android minute. Peak loudness is missing in 4.3% of the iPhone test minutes.

These problems point to a model that can handle two loudness scales and skewed movement without help, and that uses more of the audio than peak loudness alone.

---

## Final Model

### The model

My final model is a **random forest** that uses 18 features, all computed from the current minute alone, and is trained and tested on the same people as the baseline. Keeping every feature to the current minute means the model works from a person's very first minute, with nothing to collect first. Comparing a minute with the same person's earlier minutes would also be allowed (that is the kind of within-person difference the hypothesis tests found), but I leave it out to keep the model simple.

- **16 raw inputs:** peak loudness, the 13 MFCC std columns, `sound_char` (the MFCC 1 mean) and `movement`. I leave out `log_movement` and `is_still`: a tree only ever asks "is this value above or below a cutoff?", so it finds those same splits on `movement` by itself.
- **2 engineered features**, described below.
- **Why a random forest:** it handles the skewed movement values, the two loudness scales and interactions (for example, "still *and* quiet") without hand-made transformations. What keeps it from fitting the training people too closely is the limit on tree depth and leaf size, chosen below by cross-validation on held-out people. Averaging trees doesn't do that job here: each tree samples minutes, not people, so every tree sees every training person.
- **One pipeline:** a `ColumnTransformer` builds the features, a `SimpleImputer` fills missing values with the training median, and the forest comes last, all in one sklearn `Pipeline`. Each tree is trained on a random 25% of the training minutes (`max_samples=0.25`): back-to-back minutes are nearly copies of each other, so little information is lost.
- **One known leftover:** in the 1.35% of minutes with no peak loudness, raw loudness is filled in with the pooled median of about −0.43, which is on the iPhone side of the scale cutoff, while `loudness_centered` gets its own median. These minutes are few, and since all of their audio features are filled in together, a tree can still treat them as a group.

### The engineered features

Each one is something a tree can't build from the raw columns by itself:

- **`loudness_centered`**: peak loudness minus the median loudness of its phone's scale, learned from the training minutes. iPhones and Android phones record loudness on different scales, which is what broke the baseline: its one loudness coefficient mostly told the two kinds of phones apart. Peak loudness looks like the natural log of the peak amplitude (see cleaning step 7 and the loudness histogram), so a microphone with a different gain shifts every minute's value by about the same amount, and subtracting each scale's median removes that shift. Centering puts both kinds of phones on one scale, so a single split means "quieter than usual for this kind of phone", instead of the tree needing separate splits for each kind, each learned from only part of the data. A minute's own loudness tells which scale it is on: a cutoff of 1 separates them exactly (the iPhone maximum in the training minutes is 0.17 and the Android minimum is 1.79, so 0 of 218,740 minutes fall on the wrong side). This only fixes loudness, though: the MFCC std columns are also on different levels for the two kinds of phones (the median MFCC 0 std of the training minutes is 1.80 for iPhone users and 3.88 for Android users), so the forest can still tell the two kinds of phones apart.
- **`sound_variability`**: the 13 MFCC std columns, each standardized with the training mean and standard deviation, then averaged. It measures how much the sound changed during the minute overall. For the same person, sound changes less at home (the median `sound_var` is −0.61 at home vs. 0.16 away), and each MFCC std column carries part of that signal. A tree can't add columns together, so it can't build this average by itself.

### Choosing hyperparameters

I used `GridSearchCV` with the same 5 person-based folds as the baseline (stratified by phone type), so no person is in both the fitting and the scoring part of a fold. It tried every combination of:

- `max_depth` (8, 12, 16): how many questions each tree can ask in a row. Deeper trees can fit finer patterns, but also the quirks of particular people.
- `min_samples_leaf` (20, 200): the fewest training minutes allowed at the end of a branch. Larger values make smoother, less specific trees.
- `max_features` ('sqrt', 0.5): how many of the 18 features each split may choose from. Fewer makes the trees more different from each other.

The number of trees stayed at 100: more trees make the forest steadier but don't change what each tree can learn.

The best combination was **`max_depth=8`, `min_samples_leaf=200`, `max_features=0.5`**, with a mean cross-validated accuracy of 70.7%. The grid was flat: all 12 settings scored between 68.8% and 70.7%, a spread of 1.9 points, about the size of a setting's fold-to-fold standard deviation (1.8 to 2.8 points). The most consistent pattern is the leaf size: the six settings with 200 minutes per leaf scored 69.8% to 70.7%, and the six with 20 scored 68.8% to 69.8%.

Because 70.7% is the best of 12 settings scored on the same folds, it is slightly optimistic. The final model is right in 77.6% of the training minutes it was fit on, compared with 70.7% on held-out people, so it still fits the training people more closely than new people; the depth and leaf limits keep that gap in check.

### Improvement over the baseline

On the 11 test people, the final model is right in **64.3%** of minutes, compared with 50.8% for the baseline. The table also includes two reference points that use only the clock, not the sensors: the training people's majority answer for each hour, and for each time of day.

| Model | Test accuracy | Middle 95% when resampling test people |
|:---|---:|:---|
| **Final model** | **64.3%** | 56.1% to 72.2% |
| Baseline | 50.8% | 41.3% to 58.8% |
| Majority answer for each hour (training people) | 71.9% | |
| Majority answer for each time of day (training people) | 66.0% | |
| Always "at home" | 51.0% | |
| Always "away" | 49.0% | |

- **It beats the baseline for every one of the 11 test people**, by 2.9 to 47.5 points of their minutes, so the gain doesn't come from just a few of them.
- **On the same resampled test people**, the final model is ahead by 13.6 points (middle 95%: 7.8 to 19.7 points). With only 11 people, this range likely understates the real uncertainty, but every person points the same way.
- **The test accuracy is lower than the cross-validated 70.7%.** Only 5.7% of the resamples of test people reach 70.7%, so chance in who was picked is only part of the story: the CV figure is slightly optimistic, and most of the gap comes from the Android test users (see below).

**Where the improvement comes from.** To see which change matters, I cross-validated the chosen forest on the same folds, adding one group of features at a time (training people only):

| Model | Mean CV accuracy | Lowest fold | Highest fold |
|:---|---:|---:|---:|
| Always the majority | 52.7% | 47.7% | 56.6% |
| Baseline: logistic regression, 2 raw columns | 61.0% | 52.9% | 66.9% |
| Random forest, the same 2 raw columns | 64.8% | 57.9% | 68.0% |
| Random forest, 16 raw inputs | 70.6% | 67.6% | 73.4% |
| **Final model: 16 raw inputs + 2 engineered features** (best of the 12 grid settings) | **70.7%** | 68.1% | 73.6% |

- **Switching to a random forest** on the same 2 columns: 61.0% → 64.8%. A forest can split on each loudness scale separately and isn't thrown off by the skewed movement values.
- **Adding the audio texture inputs** (the 13 MFCC std columns and `sound_char`): 64.8% → 70.6%, the largest gain.
- **Adding the 2 engineered features:** 70.6% → 70.7%, no measurable change. Fold by fold, the difference is +0.9, −0.8, −0.4, +0.5 and +0.2 points, and the final model's 70.7% is the best of the 12 grid settings on these same folds.

<iframe src="assets/final_importances.html" width="650" height="420" frameborder="0"></iframe>

The forest splits most often on `sound_char` (importance 0.25) and MFCC 1 std (0.25). Both engineered features fit how the data was recorded, but neither adds accuracy:

- **`loudness_centered`** has an importance of 0.14, compared with 0.05 for raw peak loudness. Impurity importance only measures where the trees split, so this says the forest splits on the centered version more often, not that it adds accuracy: with raw loudness available, the forest reaches the same information with extra splits.
- **`sound_variability`** has an importance of 0.01. The 13 MFCC std columns are highly correlated with each other (cleaning step 7: mean \|r\| = 0.79), so their average mostly repeats what the individual columns already say.

### What it still gets wrong

<iframe src="assets/final_confusion.html" width="650" height="420" frameborder="0"></iframe>

The final model is right about 80.6% of away minutes but only 48.7% of at-home minutes, and it says "at home" for 34.3% of test minutes when 51.0% actually are. These errors are concentrated in the 5 Android test users. The table compares the share of minutes predicted at home with the actual share, for the training people (using cross-validated predictions) and the test people:

| Phone | Training: actual | Training: predicted (CV) | Test: actual | Test: predicted, final model | Test: predicted, baseline |
|:---|---:|---:|---:|---:|---:|
| iPhone | 49.3% | 47.1% | 43.6% | 43.8% | 74.5% |
| Android | 45.4% | 39.7% | 59.7% | 23.2% | 1.3% |

- **For the iPhone test users, the model behaves as it did in cross-validation:** it predicts "at home" for 43.8% of their minutes when 43.6% actually are.
- **For Android users, it under-predicts "at home" by about 6 points in cross-validation** (39.7% vs. 45.4%). But for the 5 Android test users, it predicts "at home" for only 23.2% of their minutes, when the actual share is 59.7%.
- **Their recordings look different from the training Android users'.** The median MFCC 0 std is 1.64 for the Android test users but 3.88 for the training Android users (1.76 to 1.80 for iPhone users in both sets). The pooled medians differ, but that alone doesn't show the recordings are the reason. With only 5 people, I can't tell whether these users are unusual or whether new Android phones are generally harder for the model.

**Compared with the clock.** Time of day isn't a model input: I left it out when framing the problem so the question stays about the sensors. But on its own it is a strong signal (see the time-of-day table in the exploratory analysis): the training people's majority answer for each hour is right in 71.9% of the test minutes, and their majority answer for each time of day in 66.0%. So one minute of audio and motion beats a constant guess but not the clock. Some of what the model picks up may itself be the time of day, since nights are quiet and still whether or not someone is home.

**Is it good?** It is a real improvement over a constant guess: from one minute of audio and motion alone, it is right about 64% of the time on people it has never seen, where always guessing "at home" gets 51%. But knowing only the hour does better (71.9%), and it is not reliable enough to stand in for location: it misses about half of the at-home minutes, and it works much better for some new people than for others.

---

## Fairness Analysis

### Does the final model work equally well for iPhone and Android users?

The two kinds of phones record loudness on different scales, and the final model still predicts "at home" much less often for the Android test users than they are actually home. A home-detection feature that works well on one kind of phone but not the other would shortchange that group's users, so this is the comparison I test.

- **Group X:** iPhone users among the 11 test people (6 people). **Group Y:** Android users among the test people (5 people).
- **Evaluation metric:** accuracy, pooled over each group's minutes, the same way the overall test accuracy is computed.
- **Null hypothesis:** the model is fair. Its accuracy is the same for iPhone and Android users, and the gap between the two groups is no larger than what labeling a random 5 of these 11 people "Android" would give.
- **Alternative hypothesis:** the model is not fair. Its accuracy differs between iPhone and Android users.
- **Test statistic:** the absolute difference in accuracy, \|accuracy for iPhone users − accuracy for Android users\|. It is two-sided, the conservative choice, even though the final model's results already suggested it does worse for Android users.
- **Significance level:** 0.05.

**What gets shuffled.** Minutes from the same person are nearly copies of each other, so shuffling the phone labels across the ~63,000 test minutes would treat them as independent and make almost any gap look significant. Instead, I shuffle the labels across the 11 *people*, keeping 6 iPhone and 5 Android users. There are only 462 ways to choose which 5 people are "Android", so instead of random shuffles I compute the statistic for every one of them: an exact permutation test. The price is that 11 people can only reveal a large gap: no gap smaller than 16.9 points could have been significant, so a p-value above 0.05 would not have shown that the model is fair.

### Results by group

| Phone | People | Minutes | Share at home | Share predicted at home | Accuracy | Accuracy on at-home minutes | Accuracy on away minutes |
|:---|---:|---:|---:|---:|---:|---:|---:|
| iPhone | 6 | 34,405 | 43.6% | 43.8% | 73.1% | 69.3% | 76.0% |
| Android | 5 | 29,070 | 59.7% | 23.2% | 54.0% | 30.9% | 88.3% |

<iframe src="assets/fairness_null.html" width="650" height="420" frameborder="0"></iframe>

On the test people, the final model is right in 73.1% of the iPhone users' minutes but only 54.0% of the Android users' minutes, a gap of 19.1 percentage points. Only 13 of the 462 ways of splitting the 11 test people into groups of 6 and 5 (counting the real split) give a gap at least this large, so the **p-value is 0.028**. That is below the 0.05 significance level, so I **reject the null hypothesis**: the gap is larger than what randomly relabeling these 11 people tends to produce, which suggests that, on these test people, the model works worse for the Android users.

This is the same pattern the final model's results showed, on the same people and predictions, so it isn't an independent confirmation. The test asks whether that gap is bigger than chance would produce among these 11 people.

### How the gap arises

- **Android users' at-home minutes are mostly called "away".** The model gets only 30.9% of their at-home minutes right, against 69.3% for the iPhone users. At-home minutes called "away" make up 41.3% of the Android users' minutes but only 13.4% of the iPhone users': a difference larger than the whole 19.1-point gap, partly offset by fewer away minutes called "at home" (4.7% vs. 13.6%).
- **On away minutes, the Android users actually do better** (88.3% vs. 76.0%).
- **The Android test users are also home more often** (59.7% vs. 43.6%), which makes their weak spot count for more. If they were home as often as the iPhone users, with the same accuracy within each kind of minute, the gap would be 9.8 points instead of 19.1. So the different home rates enlarge the gap, but the main contributor is the model's weakness on the Android users' at-home minutes.

### How sturdy is the result?

- **It isn't only these 5 people.** In cross-validation on the training people, the model was also less accurate for Android users (66.4% vs. 73.7%, a 7.3-point gap). So the direction isn't unique to the test group; the size of the test gap is.
- **It depends on single people.** Rerunning the test 11 times, each time leaving out one test person, gives p-values from 0.008 to 0.071, and 5 of the 11 are above 0.05. So the evidence is modest.
- **It doesn't come from a few people with many minutes.** Counting each person once instead of each minute gives a gap of 21.4 points (p = 0.009).
- **Recording differences don't clearly explain it.** As a group, the Android test users' recordings look different from the training Android users' (median MFCC 0 std 1.64 vs. 3.88), but each of them is within the range of the training Android users (1.00 to 2.25, vs. 0.79 to 6.46).

**Overall:** the model is markedly less accurate for the Android users in the test set. The same direction shows up in cross-validation on the training people, but the size of the gap depends on which few people are in the test set. As it stands, the model can't be called fair to iPhone and Android users.

---

## Conclusion

**Can a phone's audio and motion sensors tell whether someone is at home without using its location data?** Partly.

- **The signal is real.** For the same person, the phone is quieter at home (53 of 54 people) and lying still more often (52 of 55 people), and these differences hold during the day, not just at night (see Hypothesis Testing).
- **From one minute of audio and motion alone, the final model is right in 64.3% of minutes for people it has never seen**, against 51.0% for always guessing "at home". But knowing only the hour does better (71.9%), so on their own the sensors don't beat the clock (see Final Model).
- **Most of what the model uses comes from the microphone.** A random forest on loudness and movement alone reaches 64.8% in cross-validation, and adding the sound-texture columns brings it to 70.6%. That matters for the privacy point in the introduction: an app can read the accelerometer without asking, but the microphone needs permission.
- **It works much worse for some people.** It is right in 73.1% of the iPhone test users' minutes but only 54.0% of the Android test users' minutes (p = 0.028, see Fairness Analysis), mostly because it calls their at-home minutes "away".

So audio and motion can partly stand in for location, but not yet reliably: a model like this would miss about half of the at-home minutes and treat some users much worse than others.
