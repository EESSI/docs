---
json_ld:
  '@context': https://schema.org
  '@type': SoftwareApplication
  applicationCategory: DeveloperApplication
  description: "\nClimate-indices contains Python implementations of various climate\
    \ index\nalgorithms which provide a geographical and temporal picture of the severity\n\
    and duration of precipitation and temperature anomalies useful for climate\nmonitoring\
    \ and research.\n\nThe following indices are provided:\n- SPI, Standardized Precipitation\
    \ Index, utilizing both gamma and Pearson Type\n  III distributions\n- SPEI, Standardized\
    \ Precipitation Evapotranspiration Index, utilizing both\n  gamma and Pearson\
    \ Type III distributions\n- PET, Potential Evapotranspiration, utilizing either\
    \ Thornthwaite or\n  Hargreaves equations\n- PNP, Percentage of Normal Precipitation\n\
    - PCI, Precipitation Concentration Index\n"
  license: Not confirmed
  name: climate-indices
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
  softwareVersion: '[''2.4.0'']'
  url: https://monocongo.github.io/climate_indices/
---
# climate-indices



Climate-indices contains Python implementations of various climate index
algorithms which provide a geographical and temporal picture of the severity
and duration of precipitation and temperature anomalies useful for climate
monitoring and research.

The following indices are provided:
- SPI, Standardized Precipitation Index, utilizing both gamma and Pearson Type
  III distributions
- SPEI, Standardized Precipitation Evapotranspiration Index, utilizing both
  gamma and Pearson Type III distributions
- PET, Potential Evapotranspiration, utilizing either Thornthwaite or
  Hargreaves equations
- PNP, Percentage of Normal Precipitation
- PCI, Precipitation Concentration Index


<small>homepage: </small><span class="software-link">[https://monocongo.github.io/climate_indices/](https://monocongo.github.io/climate_indices/)</span>

## Available installations


|climate-indices version|Supported CPU targets|Supported GPU targets|EESSI version|Module|
| --- | --- | --- | --- | --- |
|2.4.0|`generic`: `aarch64`, `x86_64`<br/><span class="software-cpu-arm">Arm</span>: `a64fx`, `neoverse_n1`, `neoverse_v1`, `nvidia/grace`<br/><span class="software-cpu-amd">AMD</span>: `zen2`, `zen3`, `zen4`, `zen5`<br/><span class="software-cpu-intel">Intel</span>: `haswell`, `skylake_avx512`, `sapphirerapids`, `icelake`, `cascadelake`<br/>|*(none)*|<span class="software-eessi-version-202506">2025.06</span>|`climate-indices/2.4.0-foss-2025b`|

## Extensions

Overview of extensions included in climate-indices installations


### climate_indices


|`climate_indices` version|climate-indices modules that include it|
| --- | --- |
|2.4.0|`climate-indices/2.4.0-foss-2025b`|

### structlog


|`structlog` version|climate-indices modules that include it|
| --- | --- |
|25.5.0|`climate-indices/2.4.0-foss-2025b`|