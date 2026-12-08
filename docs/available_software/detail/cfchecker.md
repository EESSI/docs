---
json_ld:
  '@context': https://schema.org
  '@type': SoftwareApplication
  applicationCategory: DeveloperApplication
  description: "The CF Checker is a utility that checks the contents of a NetCDF file\
    \ complies\n with the Climate and Forecasts (CF) Metadata Convention."
  license: Not confirmed
  name: cfchecker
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
  softwareVersion: '[''4.1.0'']'
  url: https://github.com/cedadev/cf-checker
---
# cfchecker


The CF Checker is a utility that checks the contents of a NetCDF file complies
 with the Climate and Forecasts (CF) Metadata Convention.

<small>homepage: </small><span class="software-link">[https://github.com/cedadev/cf-checker](https://github.com/cedadev/cf-checker)</span>

## Available installations


|cfchecker version|Supported CPU targets|Supported GPU targets|EESSI version|Module|
| --- | --- | --- | --- | --- |
|4.1.0|`generic`: `aarch64`, `x86_64`<br/><span class="software-cpu-arm">Arm</span>: `a64fx`, `neoverse_n1`, `neoverse_v1`, `nvidia/grace`<br/><span class="software-cpu-amd">AMD</span>: `zen2`, `zen3`, `zen4`, `zen5`<br/><span class="software-cpu-intel">Intel</span>: `haswell`, `skylake_avx512`, `sapphirerapids`, `icelake`, `cascadelake`<br/>|*(none)*|<span class="software-eessi-version-202506">2025.06</span>|`cfchecker/4.1.0-foss-2025b`|

## Extensions

Overview of extensions included in cfchecker installations


### cfchecker


|`cfchecker` version|cfchecker modules that include it|
| --- | --- |
|4.1.0|`cfchecker/4.1.0-foss-2025b`|