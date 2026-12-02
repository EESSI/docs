---
json_ld:
  '@context': https://schema.org
  '@type': SoftwareApplication
  applicationCategory: DeveloperApplication
  description: '"Draco is a library for compressing and decompressing 3D geometric
    meshes and point clouds.

    It is intended to improve the storage and transmission of 3D graphics.'
  license: Not confirmed
  name: draco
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
  softwareVersion: '[''1.5.7'']'
  url: https://github.com/google/draco/
---
# draco


"Draco is a library for compressing and decompressing 3D geometric meshes and point clouds.
It is intended to improve the storage and transmission of 3D graphics.

<small>homepage: </small><span class="software-link">[https://github.com/google/draco/](https://github.com/google/draco/)</span>

## Available installations


|draco version|Supported CPU targets|Supported GPU targets|EESSI version|Module|
| --- | --- | --- | --- | --- |
|1.5.7|`generic`: `aarch64`, `x86_64`<br/><span class="software-cpu-arm">Arm</span>: `a64fx`, `neoverse_n1`, `neoverse_v1`, `nvidia/grace`<br/><span class="software-cpu-amd">AMD</span>: `zen2`, `zen3`, `zen4`, `zen5`<br/><span class="software-cpu-intel">Intel</span>: `haswell`, `skylake_avx512`, `sapphirerapids`, `icelake`, `cascadelake`<br/>|*(none)*|<span class="software-eessi-version-202506">2025.06</span>|`draco/1.5.7-foss-2025b`|