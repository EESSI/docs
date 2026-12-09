---
json_ld:
  '@context': https://schema.org
  '@type': SoftwareApplication
  applicationCategory: DeveloperApplication
  description: Pure Python implementation of bayesian global optimization with gaussian
    processes.
  license: Not confirmed
  name: bayesian-optimization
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
  softwareVersion: '[''3.4.0'']'
  url: https://bayesian-optimization.github.io/BayesianOptimization/index.html
---
# bayesian-optimization


Pure Python implementation of bayesian global optimization with gaussian processes.

<small>homepage: </small><span class="software-link">[https://bayesian-optimization.github.io/BayesianOptimization/index.html](https://bayesian-optimization.github.io/BayesianOptimization/index.html)</span>

## Available installations


|bayesian-optimization version|Supported CPU targets|Supported GPU targets|EESSI version|Module|
| --- | --- | --- | --- | --- |
|3.4.0|`generic`: `aarch64`, `x86_64`<br/><span class="software-cpu-arm">Arm</span>: `a64fx`, `neoverse_n1`, `neoverse_v1`, `nvidia/grace`<br/><span class="software-cpu-amd">AMD</span>: `zen2`, `zen3`, `zen4`, `zen5`<br/><span class="software-cpu-intel">Intel</span>: `haswell`, `skylake_avx512`, `sapphirerapids`, `icelake`, `cascadelake`<br/>|*(none)*|<span class="software-eessi-version-202506">2025.06</span>|`bayesian-optimization/3.4.0-foss-2025a`|