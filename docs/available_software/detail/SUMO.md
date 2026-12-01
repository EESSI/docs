---
json_ld:
  '@context': https://schema.org
  '@type': SoftwareApplication
  applicationCategory: DeveloperApplication
  description: 'Simulation of Urban MObility" (SUMO) is an open source, highly portable,

    microscopic and continuous traffic simulation package designed to handle large

    networks. It allows for intermodal simulation including pedestrians and comes

    with a large set of tools for scenario creation.'
  license: Not confirmed
  name: SUMO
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
  softwareVersion: '[''1.27.0'']'
  url: https://www.eclipse.org/sumo/
---
# SUMO


Simulation of Urban MObility" (SUMO) is an open source, highly portable,
microscopic and continuous traffic simulation package designed to handle large
networks. It allows for intermodal simulation including pedestrians and comes
with a large set of tools for scenario creation.

<small>homepage: </small><span class="software-link">[https://www.eclipse.org/sumo/](https://www.eclipse.org/sumo/)</span>

## Available installations


|SUMO version|Supported CPU targets|Supported GPU targets|EESSI version|Module|
| --- | --- | --- | --- | --- |
|1.27.0|`generic`: `aarch64`, `x86_64`<br/><span class="software-cpu-arm">Arm</span>: `a64fx`, `neoverse_n1`, `neoverse_v1`, `nvidia/grace`<br/><span class="software-cpu-amd">AMD</span>: `zen2`, `zen3`, `zen4`, `zen5`<br/><span class="software-cpu-intel">Intel</span>: `haswell`, `skylake_avx512`, `sapphirerapids`, `icelake`, `cascadelake`<br/>|*(none)*|<span class="software-eessi-version-202506">2025.06</span>|`SUMO/1.27.0-foss-2025b`|