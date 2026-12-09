---
json_ld:
  '@context': https://schema.org
  '@type': SoftwareApplication
  applicationCategory: DeveloperApplication
  description: '

    LSMTool is a Python package which allows for the manipulation of LOFAR sky models
    in the makesourcedb format.

    '
  license: Not confirmed
  name: LSMTool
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
  softwareVersion: '[''1.9.0'', ''1.7.0'']'
  url: https://lsmtool.readthedocs.io/en/latest/
---
# LSMTool



LSMTool is a Python package which allows for the manipulation of LOFAR sky models in the makesourcedb format.


<small>homepage: </small><span class="software-link">[https://lsmtool.readthedocs.io/en/latest/](https://lsmtool.readthedocs.io/en/latest/)</span>

## Available installations


|LSMTool version|Supported CPU targets|Supported GPU targets|EESSI version|Module|
| --- | --- | --- | --- | --- |
|1.9.0|`generic`: `aarch64`, `x86_64`, `riscv64`<br/><span class="software-cpu-arm">Arm</span>: `a64fx`, `neoverse_n1`, `neoverse_v1`, `nvidia/grace`, `aws/graviton4`<br/><span class="software-cpu-amd">AMD</span>: `zen2`, `zen3`, `zen4`, `zen5`<br/><span class="software-cpu-intel">Intel</span>: `haswell`, `skylake_avx512`, `sapphirerapids`, `icelake`, `cascadelake`, `graniterapids`<br/>|*(none)*|<span class="software-eessi-version-202606">2026.06</span>|`LSMTool/1.9.0-foss-2026.1`|
|1.7.0|`generic`: `aarch64`, `x86_64`<br/><span class="software-cpu-arm">Arm</span>: `a64fx`, `neoverse_n1`, `neoverse_v1`, `nvidia/grace`<br/><span class="software-cpu-amd">AMD</span>: `zen2`, `zen3`, `zen4`<br/><span class="software-cpu-intel">Intel</span>: `haswell`, `skylake_avx512`, `sapphirerapids`, `icelake`, `cascadelake`<br/>|*(none)*|<span class="software-eessi-version-202306">2023.06</span>|`LSMTool/1.7.0-foss-2023b`|

## Extensions

Overview of extensions included in LSMTool installations


### lsmtool


|`lsmtool` version|LSMTool modules that include it|
| --- | --- |
|1.9.0|`LSMTool/1.9.0-foss-2026.1`|
|1.7.0|`LSMTool/1.7.0-foss-2023b`|