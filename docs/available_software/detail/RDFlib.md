---
json_ld:
  '@context': https://schema.org
  '@type': SoftwareApplication
  applicationCategory: DeveloperApplication
  description: "RDFLib is a Python library for working with RDF, a simple yet powerful\
    \ language\n for representing information."
  license: Not confirmed
  name: RDFlib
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
  softwareVersion: '[''7.6.0'', ''7.1.4'']'
  url: https://github.com/RDFLib/rdflib
---
# RDFlib


RDFLib is a Python library for working with RDF, a simple yet powerful language
 for representing information.

<small>homepage: </small><span class="software-link">[https://github.com/RDFLib/rdflib](https://github.com/RDFLib/rdflib)</span>

## Available installations


|RDFlib version|Supported CPU targets|Supported GPU targets|EESSI version|Module|
| --- | --- | --- | --- | --- |
|7.6.0|`generic`: `aarch64`, `x86_64`, `riscv64`<br/><span class="software-cpu-arm">Arm</span>: `a64fx`, `neoverse_n1`, `neoverse_v1`, `nvidia/grace`, `aws/graviton4`<br/><span class="software-cpu-amd">AMD</span>: `zen2`, `zen3`, `zen4`, `zen5`<br/><span class="software-cpu-intel">Intel</span>: `haswell`, `skylake_avx512`, `sapphirerapids`, `icelake`, `cascadelake`, `graniterapids`<br/>|*(none)*|<span class="software-eessi-version-202606">2026.06</span>|`RDFlib/7.6.0-GCCcore-15.2.0`|
|7.1.4|`generic`: `aarch64`, `x86_64`<br/><span class="software-cpu-arm">Arm</span>: `a64fx`, `neoverse_n1`, `neoverse_v1`, `nvidia/grace`<br/><span class="software-cpu-amd">AMD</span>: `zen2`, `zen3`, `zen4`, `zen5`<br/><span class="software-cpu-intel">Intel</span>: `haswell`, `skylake_avx512`, `sapphirerapids`, `icelake`, `cascadelake`<br/>|*(none)*|<span class="software-eessi-version-202506">2025.06</span>|`RDFlib/7.1.4-GCCcore-14.3.0`|
|7.1.4|`generic`: `aarch64`, `x86_64`<br/><span class="software-cpu-arm">Arm</span>: `a64fx`, `neoverse_n1`, `neoverse_v1`, `nvidia/grace`<br/><span class="software-cpu-amd">AMD</span>: `zen2`, `zen3`, `zen4`<br/><span class="software-cpu-intel">Intel</span>: `haswell`, `skylake_avx512`, `sapphirerapids`, `icelake`, `cascadelake`<br/>|*(none)*|<span class="software-eessi-version-202306">2023.06</span>|`RDFlib/7.1.4-GCCcore-13.2.0`|

## Extensions

Overview of extensions included in RDFlib installations


### isodate


|`isodate` version|RDFlib modules that include it|
| --- | --- |
|0.7.2|`RDFlib/7.6.0-GCCcore-15.2.0`<br/>`RDFlib/7.1.4-GCCcore-14.3.0`|

### rdflib


|`rdflib` version|RDFlib modules that include it|
| --- | --- |
|7.6.0|`RDFlib/7.6.0-GCCcore-15.2.0`|
|7.1.4|`RDFlib/7.1.4-GCCcore-14.3.0`<br/>`RDFlib/7.1.4-GCCcore-13.2.0`|