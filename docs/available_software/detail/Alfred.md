---
json_ld:
  '@context': https://schema.org
  '@type': SoftwareApplication
  applicationCategory: DeveloperApplication
  description: "Alfred is an efficient and versatile command-line application\n that\
    \ computes multi-sample quality control metrics in a read-group aware manner.\n\
    \ Alfred supports read counting, feature annotation and haplotype-resolved consensus\n\
    \ computation using multiple sequence alignments."
  license: Not confirmed
  name: Alfred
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
  softwareVersion: '[''0.6.2'']'
  url: https://www.gear-genomics.com/alfred/
---
# Alfred


Alfred is an efficient and versatile command-line application
 that computes multi-sample quality control metrics in a read-group aware manner.
 Alfred supports read counting, feature annotation and haplotype-resolved consensus
 computation using multiple sequence alignments.

<small>homepage: </small><span class="software-link">[https://www.gear-genomics.com/alfred/](https://www.gear-genomics.com/alfred/)</span>

## Available installations


|Alfred version|Supported CPU targets|Supported GPU targets|EESSI version|Module|
| --- | --- | --- | --- | --- |
|0.6.2|`generic`: `aarch64`, `x86_64`<br/><span class="software-cpu-arm">Arm</span>: `a64fx`, `neoverse_n1`, `neoverse_v1`, `nvidia/grace`<br/><span class="software-cpu-amd">AMD</span>: `zen2`, `zen3`, `zen4`, `zen5`<br/><span class="software-cpu-intel">Intel</span>: `haswell`, `skylake_avx512`, `sapphirerapids`, `icelake`, `cascadelake`<br/>|*(none)*|<span class="software-eessi-version-202506">2025.06</span>|`Alfred/0.6.2-GCC-14.3.0`|