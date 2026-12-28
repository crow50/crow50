# Hey, I'm EJ (Ernest Baker)

DevSecOps engineer and U.S. Army veteran. I'm finishing a B.S. in Cyber Security at Stetson (May 2027), after ten years in systems analysis, network administration and automation, much of it for utilities.

I treat security as part of the design. The threat model is written before the code, scanning runs in CI, and logs are written so that tampering shows.

**I'm looking for DevSecOps work.** [ernestbaker.me](https://ernestbaker.me) · [LinkedIn](https://www.linkedin.com/in/ernestlbaker)

## What I'm building

- **[Parallax](https://github.com/crow50/Parallax-Capstone)** is my senior capstone, done on my own. Launch trackers pull from a small number of shared sources, so data that is wrong or altered upstream can spread to every application that reuses it. Parallax stores what a source said and when it was retrieved, and links each record to the one before it with SHA-256 hashes, so a record that has been changed or removed no longer matches when the hashes are recomputed. I tested this by removing and editing stored records. The README states what it cannot catch.
- **[DOOM](https://github.com/crow50/DOOM)** is a self-hosted inventory for sites, shelves and bins, with QR and NFC labels. The threat model was written before the code. The audit log is hash-chained and the application's database role cannot rewrite it. Controls are tracked against OWASP ASVS 5.0, and CI restores a backup into an empty database.
- **[Plant Dashboard](https://github.com/crow50/Plant-Dashboard)** is a phone app for tracking a garden. It works offline and keeps the garden on the device. The plant guides list their sources, record toxicity for people and pets, and show feeding amounts only after a person has reviewed that section. It is served with a strict CSP and Trusted Types.
- **[LibraryAssembler](https://github.com/crow50/libraryassembler)** keeps a household's ebooks and audiobooks organized and finds the ones that are missing, in the style of Sonarr and Radarr. Events are recorded on a provenance model based on W3C PROV-DM, and conflicting metadata from different sources is resolved by truth discovery.
- **[Rocket Junkie](https://github.com/crow50/rocket-junkie)** is an Android app for watching rocket launches, written in Kotlin. A Cloudflare Worker polls Launch Library 2 and stores each launch with its source and how fresh the data is, and the app shows that to the user. The user's location and the launches they follow stay on the phone.

**AI use.** The words in my Parallax paper are my own; Claude was used for ideation, problem review, code review, research support and documentation support, as the capstone poster discloses. DOOM, Plant Dashboard, LibraryAssembler and Rocket Junkie are built with Claude Code, an AI coding agent, under the rules in each repository's `AGENTS.md` or `CLAUDE.md`. The descriptions above were drafted with Claude Code from each repository's README and code.

## Earlier security work

- **[Secret scanning](https://github.com/crow50/Gitleaks-Secret-Scanning)**: Gitleaks in CI and in pre-commit hooks
- **[Container vulnerabilities](https://github.com/crow50/trivy-container-security)**: Trivy scans in a build pipeline
- **[Supply chain security with SBOM](https://github.com/crow50/supply-chain-security-with-sbom)**: Syft and Grype in CI
- **Machine learning**: predicting CVSS severity from about 156,000 NVD records (R² 0.986), a course project
- **[Alpaca](https://github.com/crow50/alpaca)**: builds cyber ranges from procedurally generated vulnerability lattices
- **[ernest-portfolio](https://github.com/crow50/ernest-portfolio)**: the source for my site and résumé, deployed from GitHub to Cloudflare

## Homelab

- Active: Docker, Postgres, n8n
- Running: [DOOM](https://github.com/crow50/DOOM)
- Past: k3s, Pi-hole, Traefik, Proxmox, VMware, pfSense, OpenWrt, UniFi

GitHub: @crow50
