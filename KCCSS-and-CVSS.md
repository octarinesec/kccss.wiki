You might wonder why create a new scoring system when [CVSS](https://www.first.org/cvss/) already exists. There are several differences that lead us to create a new framework.

# Configurations vs Vulnerabilities

KCCSS and CVSS rate two very fundamentally different things: configuration settings (KCCSS) vs vulnerabilities (CVSS). Vulnerabilities are software flaws that should not exist in the first place, and should eventually be corrected (ideally). Configuration settings may be insecure, unsafe, against best practices, but may have a good reason to be used. There are legitimate uses for privileged containers, or containers running as root.

Vulnerabilities are always bad. But configuration settings could be bad (risks), neutral (no incidence on security) or good (remediation that mitigate other unsafe settings). KCCSS as a concept of both risks and remediations as separate rules. The description and scoring of risks in KCCSS is almost identical to CVSS.
Individual risks vs Global risk
CVSS rate vulnerabilities individually. KCCSS aims at rating a workload made of multiple individual risks. KCCSS has an additional formula that creates a unique global risk score from multiple individual risks and remediations.

# Predefined rules

CVSS is, as it core, a formula to rate risks. Other organizations, such as Mitre, release vulnerability information that include the CVSS scoring. Kuberentes comes with a “fixed” set of configuration settings, so it makes sense to include a list of rules along with the scoring formula. Another source of inspiration for providing a list of rules is the  Common Configuration Enumeration ([CCE](https://nvd.nist.gov/config/cce/index)) which provides security check lists for multiple software and OS.

# KCCSS and CCSS

The Common Configuration Scoring System (CCSS) is an extension of CVSS for configurations. But CCSS is based on version 2 of CVSS. CVSS is not version 3, with quite many improvements over version 2. CCSS does not seem to be much used in practice.

All these differences with existing security scoring framework lead us to build a new one that takes the best elements of existing frameworks (we don’t want to reinvent what already works) in the content of Kubernetes.
