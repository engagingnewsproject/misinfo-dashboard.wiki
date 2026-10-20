# The four sites

One repo deploys four websites. Truth Sleuth and Caffeine each have a live site and a study site. There is no separate Caffeine copy to keep in sync.

A study site is for the Prolific research sample. People there skip the "pick a newsroom" step, and every report goes to the **Prolific sample** agency. They also skip the confirm-your-email step. The live sites still require that email click. Study sign-up asks for a Prolific ID stored separately from the name, leaves the name blank, and does not show the newsroom-contact checkbox. Study reports sit in the same database as the matching live app. Find them by the Prolific sample agency.

A deploy is a study site only when both of these are set: `NEXT_PUBLIC_FIXED_REPORT_AGENCY_ID` and `NEXT_PUBLIC_FIXED_REPORT_AGENCY_NAME`. Live Caffeine always sends reports to Test Agency, but that agency is written into the Caffeine brand file, so live Caffeine is not a study site.

## Truth Sleuth (live)

The original site, and the one newsrooms use. The nightly pipeline that watches untrustworthy sites imports its reports here, not on the study sites.

- URL: https://truthsleuthlocal--misinfo-5d004.us-central1.hosted.app
- Host: Firebase App Hosting
- Firebase project: `misinfo-5d004`
- Reports go to the newsroom the person picks in their state

## Truth Sleuth Study

The Prolific copy of Truth Sleuth. Same Firebase project and same database as the live site.

- URL: https://truthsleuth-study.netlify.app
- Host: Netlify
- Firebase project: `misinfo-5d004`
- Reports go to Prolific sample

`apphosting.study.yaml` still names an older App Hosting address, `https://truthsleuthstudy--misinfo-5d004.us-central1.hosted.app`. That file is not the public Truth Sleuth Study site.

## Caffeine (live)

The live Caffeine dashboard. People still confirm their email.

- URL: https://caffeine-dashboard.netlify.app
- Host: Netlify
- Firebase project: `caffeine-app-d8cd8`
- Reports go to Test Agency

## Caffeine Study

The Prolific copy of Caffeine. Same Firebase project and same database as live Caffeine. It works like Truth Sleuth Study: no confirmation email, and every report goes to Prolific sample.

- URL: https://caffeine-study.netlify.app
- Host: Netlify
- Firebase project: `caffeine-app-d8cd8`
- Reports go to Prolific sample
