# Run Hub V2.1

A phone-friendly, installable running planner. All workout data is stored locally in this browser using localStorage.

## Training profile
- Half marathon: May 2, 2027 — 1:35:00 (about 4:30/km)
- Full marathon: October 17, 2027 — 3:20:00 (about 4:44/km)
- Current volume: 30–40 km/week; planner baseline 35 km
- Runs: target 5–6 per week; preferred schedule supports six
- Easy pace: 5:30–5:45/km
- Benchmarks: 5K 21:13; 10K 47:00
- Supplemental training: 3 strength sessions + Thursday recovery spin/mobility

## Phase calendar
**Half cycle:** Base Dec 14, 2026–Feb 7, 2027 (8 weeks); Build Feb 8–Mar 28 (7 weeks); Peak Mar 29–Apr 18 (3 weeks); Taper Apr 19–May 2 (2 weeks).

**Transition:** May 3–9, 2027 planned recovery week.

**Full cycle:** Base May 10–Jun 20 (6 weeks); Build Jun 21–Sep 5 (11 weeks); Peak Sep 6–Oct 3 (4 weeks); Taper Oct 4–17 (2 weeks). The half marathon is treated as a fitness milestone on the way to the full, not a separate season. Recovery after the half should be extended if soreness, fatigue or injury symptoms persist.

Phase lengths are a practical planning framework, not a scientifically proven universal formula. Research supports periodization and a taper, but does not establish one ideal base/build/peak split for every recreational runner. A 2023 systematic review/meta-analysis found that endurance performance can improve with a taper of up to 21 days, typically reducing volume around 41–60% while maintaining some intensity and frequency. The selected two-week taper is consistent with this evidence.

## Weekly rhythm
- Monday: easy run + moderate lower-body strength
- Tuesday: speed intervals
- Wednesday: easy recovery run + upper-body/core strength
- Thursday: no running; easy recovery spin + mobility
- Friday: tempo/threshold run
- Saturday: easy run + short, light strength/prehab
- Sunday: long run

This is a six-run structure. If using five runs in a particular week, omit Saturday's easy run first. Keep at least one easy day between quality sessions; Thursday is deliberately run-free. If strength makes the next run worse, reduce its load or move it.

## Adaptive guidance
The weekly suggestion uses a 35 km starting reference, the current race phase, lighter fourth weeks, and the latest fatigue/recovery/mileage check-in. It does not increase mileage just because workouts were completed. Suggestions are conservative estimates, not a coach or medical assessment.

## Research references
- Wang Z, Wang Y, Gao W, Zhong Y. (2023). *Effects of tapering on performance in endurance athletes: A systematic review and meta-analysis.* PLOS ONE, 18(5), e0282838. https://doi.org/10.1371/journal.pone.0282838
- Casado A, et al. (2022). *Training Periodization, Methods, Intensity Distribution, and Volume in Highly Trained and Elite Distance Runners: A Systematic Review.* International Journal of Sports Physiology and Performance. https://pubmed.ncbi.nlm.nih.gov/35418513/
- Kenneally M, Casado A, Santos-Concejero J. (2018). *The Effect of Periodization and Training Intensity Distribution on Middle- and Long-Distance Running Performance: A Systematic Review.* https://pubmed.ncbi.nlm.nih.gov/29182410/

## Deploy
Upload the contents of this folder to the root of your GitHub Pages repository, replacing the existing app files. Commit to `main`. The service-worker cache has been versioned so clients can fetch the updated app.


## Version 2.2 calendar visibility update
Calendar days now use visible tinted backgrounds as well as coloured top borders and phase labels: Base (lime), Build (electric orange), Peak (blue), Taper (purple), and Recovery (warm off-white). The service-worker cache version has been incremented so installed browsers can fetch the updated files.

When uploading to GitHub Pages, upload the seven files inside this folder directly into the repository root (not the containing folder and not the ZIP). After deployment, reload the site. On iPhone, close and reopen the installed app; if it remains stale, open the site in Safari and refresh before launching the home-screen app again.
