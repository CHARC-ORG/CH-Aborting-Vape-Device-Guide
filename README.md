# CH Aborting Vape Device Guide

A harm-reduction guide for cluster headache patients on how to choose, set up and use vape devices (510 carts and batteries, pods, RTA tanks on box mods, e-rigs) to vaporize N,N-DMT for aborting attacks.

**Not medical advice.** This guide covers device setup and inhalation technique only. It does not cover making or getting DMT. Read the safety and drug-interaction chapter of the [ClusterInfo DMT guide](https://www.clusterinfo.org/en/guides/dmt-for-cluster-headaches) before first use.

## Read it

The whole guide is one self-contained page: `index.html`. Open it in any browser, online or offline.

When GitHub Pages is turned on for this repository (Settings → Pages → Deploy from a branch → `main` / root), the guide is live at:

https://charc-org.github.io/CH-Aborting-Vape-Device-Guide/

### ClusterInfo-styled version

`clusterinfo.html` is the same guide in the colors and layout of clusterinfo.org, with light and dark modes. It is generated, so don't edit it by hand. After changing `index.html` (words) or `tools/clusterinfo.css` (look), run:

```
python3 tools/build_clusterinfo.py
```

A GitHub Action (`.github/workflows/build-clusterinfo.yml`) runs that script and commits the result whenever a change to `index.html`, the script or the CSS is pushed to `main`, so the two pages stay in step even if you edit the guide directly on GitHub.

## Contents

- Heat-zone chart: where common setups land between "too cool" and "combustion"
- Volts, watts and ohms in plain terms
- Device families: 510 carts, pods, RTA tanks, e-rigs
- 510 carts and batteries in depth, with a per-puff weighing calculator
- Mix ratios by device
- Inhale and hold technique
- Troubleshooting and safety
- Australia: vape hardware rules, a dated table of device types, lawful routes for cluster headache care, and quit-nicotine support, with official sources

## Contributing

Corrections are welcome, especially device specs marked **Check** in the guide. Open an issue or a pull request that edits `index.html`, and include a source (a maker page, manual or your own measurements) for any spec you change.

## Updating the Australia chapter

The Australia chapter (`id="australia"` in `index.html`) is built to be kept current:

1. Change the **Last checked** date at the top of the chapter.
2. Edit the row for the device type in the device table (`id="au-devices"`), including its **Checked** date. Add a row for any new device family.
3. Add each new source to the chapter's source list (A1, A2, ...) with the date you read it.

Keep it factual: describe the law and cite official pages (TGA, Office of Drug Control, legislation.gov.au). No advice on getting around customs or the law.

## Companion tools

The guide links out to two browser tools, from "Start here", from the weighing
section and from the end of the technique chapter. Keep those links working.

- **[Dose estimator](https://charc-org.github.io/nndmt-ch-dose-estimator/)**
  ([source](https://github.com/CHARC-ORG/nndmt-ch-dose-estimator)): estimates coil
  temperature and mg of DMT per puff from device settings. Also the source of this
  guide's device temperature estimates, so the two must agree: change the device
  tables in both, or neither.
- **[Outcome tracker](https://charc-org.github.io/ch-dmt-abort-outcome-tracker/)**
  ([source](https://github.com/CHARC-ORG/ch-dmt-abort-outcome-tracker)): logs abort
  attempts (Kip level, device, dose, outcome, side effects) for community research.

## Related

- [ClusterInfo.org](https://www.clusterinfo.org/en)

## License

MIT, see [LICENSE](LICENSE). Harm-reduction information only, not medical advice.
