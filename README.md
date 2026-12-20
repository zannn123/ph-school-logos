# PH School Logos

Names and logos of schools in the Philippines, ready for a "Where do you study?" picker:

- **Colleges and universities**: 2,350 campuses from CHED's directory of higher education institutions.
- **Junior and senior high schools**: 17,565 public and private schools from DepEd's SY 2025-2026 enrollment data.

Current counts are in [`stats.json`](stats.json).

## Files

| File | What it holds |
|---|---|
| `colleges.json` | `name`, `campus`, `place`, `short`, `initials`, `logo`, `logo_source` |
| `highschools.json` | `deped_id`, `name`, `campus`, `place`, `short`, `initials`, `offers` (JHS, SHS or JHS+SHS), `logo`, `logo_source` |
| `logos/*.webp` | 64 × 64 px logos. A school's campuses share one file. |

Schools without a logo have `"logo": null`. Show their `initials` instead.

### Using a logo from a CDN

```
https://cdn.jsdelivr.net/gh/zannn123/ph-school-logos@main/<logo>
```

For example: `https://cdn.jsdelivr.net/gh/zannn123/ph-school-logos@main/logos/jrmsu.edu.ph.webp`

High school logos are stored by DepEd school ID: `logos/hs/<deped_id>.webp`. New ones are still being added, so an app can request a high school's logo by its ID and show the initials if the file isn't there yet.

## Where the logos come from

`logo_source` records where each logo was found:

- **`website`**: the icon on the school's own website, as listed by CHED.
- **`wikipedia`**: the seal or logo on the school's English Wikipedia article.
- **`image-search`**: the top image result for "<school> logo".
- **`facebook`**: the profile picture of the school's official Facebook page. A page only counts if its address contains the school's initials, its key words or its DepEd school ID.

Every college logo was checked by eye. Rejected were:

- student council, alumni and department logos
- city seals
- posters and photos
- schools abroad with similar names

High school logos are matched automatically, so a few may be wrong. Please report them.

## Corrections and removal

Found a wrong logo, or represent a school that wants its logo removed? Open an issue with the school's name, and its DepEd school ID if it has one. A wrong logo is removed rather than guessed again.

## Credits and terms

- College list: Commission on Higher Education (CHED), [Higher Education Institutions directory](https://legacy.ched.gov.ph/list-of-higher-education-institutions-2/).
- High school list: Department of Education (DepEd), [Project Bukas machine-ready files](https://www.deped.gov.ph/machine-ready-files/), "Enrollment in SY 2025-2026". Names and places are kept as published. Only editorial clean-up was applied: letter case, and abbreviations such as "NHS" spelled out. This project is not endorsed by DepEd.
- **Logos**: every logo is the property and trademark of its school. They are included only so students can recognise their school. Their use here does not imply any affiliation or endorsement.
