---
json_ld:
  '@context': https://schema.org
  '@type': SoftwareApplication
  applicationCategory: DeveloperApplication
  description: PfamScan is used to search a FASTA sequence against a library of Pfam
    HMM.
  license: Not confirmed
  name: PfamScan
  offers:
    '@type': Offer
    price: 0
  operatingSystem: LINUX
  review:
    '@type': Review
    author:
      '@type': Organization
      name: EESSI
    reviewBody: Application has been successfully made available on all architectures
      supported by EESSI
    reviewRating:
      '@type': Rating
      ratingValue: 5
  softwareRequirements: See https://www.eessi.io/docs/ for how to make EESSI available
    on your system
  softwareVersion: '[''1.6'']'
  url: https://www.ebi.ac.uk/seqdb/confluence/display/THD/PfamScan
---
# PfamScan


PfamScan is used to search a FASTA sequence against a library of Pfam HMM.

<small>homepage: </small><span class="software-link">[https://www.ebi.ac.uk/seqdb/confluence/display/THD/PfamScan](https://www.ebi.ac.uk/seqdb/confluence/display/THD/PfamScan)</span>

## Available installations


|PfamScan version|Supported CPU targets|Supported GPU targets|EESSI version|Module|
| --- | --- | --- | --- | --- |
|1.6|`generic`: `aarch64`, `x86_64`<br/><span class="software-cpu-arm">Arm</span>: `a64fx`, `neoverse_n1`, `neoverse_v1`, `nvidia/grace`<br/><span class="software-cpu-amd">AMD</span>: `zen2`, `zen3`, `zen4`, `zen5`<br/><span class="software-cpu-intel">Intel</span>: `haswell`, `skylake_avx512`, `sapphirerapids`, `icelake`, `cascadelake`<br/>|*(none)*|<span class="software-eessi-version-202506">2025.06</span>|`PfamScan/1.6-gompi-2025a`|