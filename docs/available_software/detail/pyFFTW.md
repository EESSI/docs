---
json_ld:
  '@context': https://schema.org
  '@type': SoftwareApplication
  applicationCategory: DeveloperApplication
  description: "A pythonic wrapper around FFTW, the FFT library, presenting a unified\
    \ interface\n for all the supported transforms."
  license: Not confirmed
  name: pyFFTW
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
  softwareVersion: '[''0.15.1'']'
  url: https://github.com/pyFFTW/pyFFTW
---
# pyFFTW


A pythonic wrapper around FFTW, the FFT library, presenting a unified interface
 for all the supported transforms.

<small>homepage: </small><span class="software-link">[https://github.com/pyFFTW/pyFFTW](https://github.com/pyFFTW/pyFFTW)</span>

## Available installations


|pyFFTW version|Supported CPU targets|Supported GPU targets|EESSI version|Module|
| --- | --- | --- | --- | --- |
|0.15.1|`generic`: `aarch64`, `x86_64`<br/><span class="software-cpu-arm">Arm</span>: `a64fx`, `neoverse_n1`, `neoverse_v1`, `nvidia/grace`<br/><span class="software-cpu-amd">AMD</span>: `zen2`, `zen3`, `zen4`, `zen5`<br/><span class="software-cpu-intel">Intel</span>: `haswell`, `skylake_avx512`, `sapphirerapids`, `icelake`, `cascadelake`<br/>|*(none)*|<span class="software-eessi-version-202506">2025.06</span>|`pyFFTW/0.15.1-foss-2025b`|