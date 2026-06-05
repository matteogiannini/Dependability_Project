# Android Malware Analysis — Dependable and Secure Systems

A practical **malware analysis** study of real Android applications, carried out for the *Dependable and Secure Systems* course, Master's Degree in Cybersecurity, University of Pisa.

The project analyses a set of malicious Android APKs using a combination of online reputation services, static analysis, and dynamic analysis, and documents the indicators, behaviours, and capabilities of each malware sample.

## Scope

For each analysed APK the report covers:

- **Reputation / antimalware screening** — detection results and metadata from VirusTotal.
- **Automated assessment** — analysis with the MobSF (Mobile Security Framework).
- **Static analysis** — inspection of the `AndroidManifest.xml` (permissions, components) and decompiled code.
- **Dynamic analysis** — observation of runtime behaviour.

Samples examined include a **Trojan-SLocker** (ransomware/locker) and an SMS-stealing **Trojan-Spy (smsspy/SmForw)**, among others.

## Repository structure

```
.
├── Project Report.pdf   # Full malware analysis report
└── README.md
```

## Documentation

`Project Report.pdf` contains the complete analysis: the list of APKs studied, the tools used, and a per-sample breakdown of static, dynamic, and reputation findings.

## Authors

Francesco Camaccioli · Giacomo Lombardi · Matteo Giannini
