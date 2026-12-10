---
json_ld:
  '@context': https://schema.org
  '@type': SoftwareApplication
  applicationCategory: DeveloperApplication
  description: 'Black is the uncompromising Python code formatter.

    By using it, you agree to cede control over minutiae of hand-formatting.

    In return, Black gives you speed, determinism, and freedom from pycodestyle nagging
    about formatting.

    You will save time and mental energy for more important matters.


    Blackened code looks the same regardless of the project you''re reading.

    Formatting becomes transparent after a while and you can focus on the content
    instead.


    Black makes code review faster by producing the smallest diffs possible.

    '
  license: Not confirmed
  name: black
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
  softwareVersion: '[''26.10.1'', ''26.1.0'']'
  url: https://black.readthedocs.io
---
# black


Black is the uncompromising Python code formatter.
By using it, you agree to cede control over minutiae of hand-formatting.
In return, Black gives you speed, determinism, and freedom from pycodestyle nagging about formatting.
You will save time and mental energy for more important matters.

Blackened code looks the same regardless of the project you're reading.
Formatting becomes transparent after a while and you can focus on the content instead.

Black makes code review faster by producing the smallest diffs possible.


<small>homepage: </small><span class="software-link">[https://black.readthedocs.io](https://black.readthedocs.io)</span>

## Available installations


|black version|Supported CPU targets|Supported GPU targets|EESSI version|Module|
| --- | --- | --- | --- | --- |
|26.10.1|`generic`: `aarch64`, `x86_64`, `riscv64`<br/><span class="software-cpu-arm">Arm</span>: `a64fx`, `neoverse_n1`, `neoverse_v1`, `nvidia/grace`, `aws/graviton4`<br/><span class="software-cpu-amd">AMD</span>: `zen2`, `zen3`, `zen4`, `zen5`<br/><span class="software-cpu-intel">Intel</span>: `haswell`, `skylake_avx512`, `sapphirerapids`, `icelake`, `cascadelake`, `graniterapids`<br/>|*(none)*|<span class="software-eessi-version-202606">2026.06</span>|`black/26.10.1-GCCcore-15.2.0`|
|26.1.0|`generic`: `aarch64`, `x86_64`<br/><span class="software-cpu-arm">Arm</span>: `a64fx`, `neoverse_n1`, `neoverse_v1`, `nvidia/grace`<br/><span class="software-cpu-amd">AMD</span>: `zen2`, `zen3`, `zen4`, `zen5`<br/><span class="software-cpu-intel">Intel</span>: `haswell`, `skylake_avx512`, `sapphirerapids`, `icelake`, `cascadelake`<br/>|*(none)*|<span class="software-eessi-version-202506">2025.06</span>|`black/26.1.0-GCCcore-14.3.0`|

## Extensions

Overview of extensions included in black installations


### black


|`black` version|black modules that include it|
| --- | --- |
|26.10.1|`black/26.10.1-GCCcore-15.2.0`|
|26.1.0|`black/26.1.0-GCCcore-14.3.0`|

### pytokens


|`pytokens` version|black modules that include it|
| --- | --- |
|0.4.1|`black/26.10.1-GCCcore-15.2.0`<br/>`black/26.1.0-GCCcore-14.3.0`|