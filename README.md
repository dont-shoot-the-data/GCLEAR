# G-CLEAR

**Gig Worker Comprehensive Lethal Evidence Analysis Report, 2016–2025**

### 🔗 [dont-shoot-the-data.github.io/GCLEAR](https://dont-shoot-the-data.github.io/GCLEAR/)

Four organizations have published counts of app-based rideshare and delivery drivers killed on the job: Uber, Lyft, Gig Workers Rising and The Markup. None of them reported the race of a single suspect, and none kept suspects as data. (Gig Workers Rising's 2022 report names the two people charged in one killing, in a footnote.)

This study verified every case from 2016 through 2025 against court records, police statements and news coverage, and identified the people charged.

## Principal findings

- **164 drivers killed**: 163 homicides plus 1 police-involved death. 116 homicides solved or charged; 35 unsolved.
- **155 counted suspects; 131 with a coded race.** 102 of the 131 are Black (77.9%), 5.7 times the Black share of the US population.
- **Data files:** `gclear_suspects.csv` and `gclear_victims.csv`, one row per person, with race source and source tier.
- **Independent audit (Nov 2026):** three out-of-scope victims moved to possible cases, two co-defendants counted separately, three unsupported race calls recoded as undetermined, one platform corrected, p-values replaced with confidence intervals.
- **Follow-up review (Nov 2026):** source URLs added to both CSVs, metro counts and minors denominator corrected, suspect cards now say charged/convicted rather than "killed", confidence-interval caveat added. The two legacy race codes (Powell, Phillips) were confirmed Black in Indiana and Michigan prison records. Open: no independent second coder.
- **December 2026 update:** two people found not guilty by reason of insanity and one entry for unidentified people removed, one juvenile added, one race coded, suspect ages recomputed.
- **December 10, 2026:** the two people found not guilty by reason of insanity (Aaron Christopher Kelly and Brandon Jacobs) are counted again. An insanity verdict means the court found the person did the killing but was not legally responsible.
- **December 8, 2026 audit:** every chart rebuilt from the data files; people whose murder charges were dropped are no longer counted; people charged with or convicted of the killing who had been missed were added. The court outcome of every suspect still listed as charged was searched; eight are now listed as convicted, two are no longer counted and one was added.
- **The passenger is the leading threat.** In 57 of 110 cases with a documented relationship, the killer was the passenger the app sent.
- **One in five suspects was a minor.** The average suspect was 24; the average victim was 42.
- **Half the killings crossed racial lines**, against roughly 20% in national homicide.

Every person's race is labeled with its source: a booking, prison or court record, a published photo, or a news report. Suspects whose race could not be verified are left out of the race counts, not assigned one.

## What is here

| File | Contents |
|---|---|
| `index.html` | Main report: abstract, introduction, charts, year index, case study, research paper, suspects and victims galleries, objections, discussion, references |
| `2016.html` – `2025.html` | One page per year: full case table with photos and race sources, charts, corrections to circulating lists |
| `og-image.jpg` | Link preview image |
| `locations.html` | Redirects to the main report |

## Method in brief

Counted: intentional killings of a driver working for an app-based rideshare or delivery platform, or killed in direct connection with that work. Excluded: vehicle crashes, cases with no app named, no homicide ruling, or no charge. Suspects counted are people charged with the killing, plus killers identified by police who died before they could be charged. Acquittals, dismissals, accessories and people charged in a different killing are shown but not counted. No rate per driver, per trip or per capita is computed, because no public source records how many app drivers work in a given place or year. Every total is a floor.

## Sources and thanks

Gig Workers Rising's database is the backbone of the 2017 through April 2023 roster. The Markup's open datasets were checked name by name. National Conservative's running list was used as a final cross-check for every year. Full references and acknowledgments are in the report.

Corrections are welcome and will be published.

**Companion study:** [T-CLEAR](https://dont-shoot-the-data.github.io/TCLEAR/)

*Cover image: dashcam still from the car of Christina Spicuzza, an Uber driver killed in Monroeville, Pennsylvania, in February 2022. Her killer was convicted of first-degree murder and sentenced to life without parole. Her case is the study's case study and appears on the 2022 page.*
