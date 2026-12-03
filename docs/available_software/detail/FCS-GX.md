---
json_ld:
  '@context': https://schema.org
  '@type': SoftwareApplication
  applicationCategory: DeveloperApplication
  description: 'FCS-GX detects contamination from foreign organisms in genome sequences.

    This tool is one module within the NCBI Foreign Contamination Screening (FCS)
    program suite.'
  license: Not confirmed
  name: FCS-GX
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
  softwareVersion: '[''0.5.5'']'
  url: https://github.com/ncbi/fcs-gx/
---
# FCS-GX


FCS-GX detects contamination from foreign organisms in genome sequences.
This tool is one module within the NCBI Foreign Contamination Screening (FCS) program suite.

<small>homepage: </small><span class="software-link">[https://github.com/ncbi/fcs-gx/](https://github.com/ncbi/fcs-gx/)</span>

## Available installations


|FCS-GX version|Supported CPU targets|Supported GPU targets|EESSI version|Module|
| --- | --- | --- | --- | --- |
|0.5.5|`generic`: `x86_64`<br/><span class="software-cpu-arm">Arm</span>: <br/><span class="software-cpu-amd">AMD</span>: `zen2`, `zen3`, `zen4`, `zen5`<br/><span class="software-cpu-intel">Intel</span>: `haswell`, `skylake_avx512`, `sapphirerapids`, `icelake`, `cascadelake`<br/>|*(none)*|<span class="software-eessi-version-202506">2025.06</span>|`FCS-GX/0.5.5-GCC-14.3.0`|