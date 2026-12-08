---
json_ld:
  '@context': https://schema.org
  '@type': SoftwareApplication
  applicationCategory: DeveloperApplication
  description: S3FS builds on aiobotocore to provide a convenient Python filesystem
    interface for S3..
  license: Not confirmed
  name: s3fs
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
  softwareVersion: '[''2025.10.0'']'
  url: https://github.com/fsspec/s3fs/
---
# s3fs


S3FS builds on aiobotocore to provide a convenient Python filesystem interface for S3..

<small>homepage: </small><span class="software-link">[https://github.com/fsspec/s3fs/](https://github.com/fsspec/s3fs/)</span>

## Available installations


|s3fs version|Supported CPU targets|Supported GPU targets|EESSI version|Module|
| --- | --- | --- | --- | --- |
|2025.10.0|`generic`: `aarch64`, `x86_64`<br/><span class="software-cpu-arm">Arm</span>: `a64fx`, `neoverse_n1`, `neoverse_v1`, `nvidia/grace`<br/><span class="software-cpu-amd">AMD</span>: `zen2`, `zen3`, `zen4`, `zen5`<br/><span class="software-cpu-intel">Intel</span>: `haswell`, `skylake_avx512`, `sapphirerapids`, `icelake`, `cascadelake`<br/>|*(none)*|<span class="software-eessi-version-202506">2025.06</span>|`s3fs/2025.10.0-foss-2025b`|

## Extensions

Overview of extensions included in s3fs installations


### fsspec


|`fsspec` version|s3fs modules that include it|
| --- | --- |
|2025.10.0|`s3fs/2025.10.0-foss-2025b`|

### s3fs


|`s3fs` version|s3fs modules that include it|
| --- | --- |
|2025.10.0|`s3fs/2025.10.0-foss-2025b`|