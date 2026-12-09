---
json_ld:
  '@context': https://schema.org
  '@type': SoftwareApplication
  applicationCategory: DeveloperApplication
  description: '

    LoSoTo: LOFAR solutions tool

    '
  license: Not confirmed
  name: LoSoTo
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
  softwareVersion: '[''2.7.1'', ''2.5.0'']'
  url: https://revoltek.github.io/losoto/
---
# LoSoTo



LoSoTo: LOFAR solutions tool


<small>homepage: </small><span class="software-link">[https://revoltek.github.io/losoto/](https://revoltek.github.io/losoto/)</span>

## Available installations


|LoSoTo version|Supported CPU targets|Supported GPU targets|EESSI version|Module|
| --- | --- | --- | --- | --- |
|2.7.1|`generic`: `aarch64`, `x86_64`, `riscv64`<br/><span class="software-cpu-arm">Arm</span>: `a64fx`, `neoverse_n1`, `neoverse_v1`, `nvidia/grace`, `aws/graviton4`<br/><span class="software-cpu-amd">AMD</span>: `zen2`, `zen3`, `zen4`, `zen5`<br/><span class="software-cpu-intel">Intel</span>: `haswell`, `skylake_avx512`, `sapphirerapids`, `icelake`, `cascadelake`, `graniterapids`<br/>|*(none)*|<span class="software-eessi-version-202606">2026.06</span>|`LoSoTo/2.7.1-foss-2026.1`|
|2.5.0|`generic`: `aarch64`, `x86_64`<br/><span class="software-cpu-arm">Arm</span>: `a64fx`, `neoverse_n1`, `neoverse_v1`, `nvidia/grace`<br/><span class="software-cpu-amd">AMD</span>: `zen2`, `zen3`, `zen4`<br/><span class="software-cpu-intel">Intel</span>: `haswell`, `skylake_avx512`, `sapphirerapids`, `icelake`, `cascadelake`<br/>|*(none)*|<span class="software-eessi-version-202306">2023.06</span>|`LoSoTo/2.5.0-foss-2023b`|

## Extensions

Overview of extensions included in LoSoTo installations


### configparser


|`configparser` version|LoSoTo modules that include it|
| --- | --- |
|7.2.0|`LoSoTo/2.5.0-foss-2023b`|

### LoSoTo


|`LoSoTo` version|LoSoTo modules that include it|
| --- | --- |
|2.5.0|`LoSoTo/2.5.0-foss-2023b`|

### losoto


|`losoto` version|LoSoTo modules that include it|
| --- | --- |
|2.7.1|`LoSoTo/2.7.1-foss-2026.1`|

### progressbar


|`progressbar` version|LoSoTo modules that include it|
| --- | --- |
|2.5|`LoSoTo/2.7.1-foss-2026.1`|