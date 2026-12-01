---
json_ld:
  '@context': https://schema.org
  '@type': SoftwareApplication
  applicationCategory: DeveloperApplication
  description: '

    This is a simple library to load images of various formats as SDL surfaces.  It

    can load BMP, GIF, JPEG, LBM, PCX, PNG, PNM (PPM/PGM/PBM), QOI, TGA, XCF, XPM,

    and simple SVG format images. It can also load AVIF, JPEG-XL, TIFF, and WebP

    images, depending on build options (see the note below for details.)

    '
  license: Not confirmed
  name: SDL2_image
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
  softwareVersion: '[''2.8.8'']'
  url: https://github.com/libsdl-org/SDL_image
---
# SDL2_image



This is a simple library to load images of various formats as SDL surfaces.  It
can load BMP, GIF, JPEG, LBM, PCX, PNG, PNM (PPM/PGM/PBM), QOI, TGA, XCF, XPM,
and simple SVG format images. It can also load AVIF, JPEG-XL, TIFF, and WebP
images, depending on build options (see the note below for details.)


<small>homepage: </small><span class="software-link">[https://github.com/libsdl-org/SDL_image](https://github.com/libsdl-org/SDL_image)</span>

## Available installations


|SDL2_image version|Supported CPU targets|Supported GPU targets|EESSI version|Module|
| --- | --- | --- | --- | --- |
|2.8.8|`generic`: `aarch64`, `x86_64`<br/><span class="software-cpu-arm">Arm</span>: `a64fx`, `neoverse_n1`, `neoverse_v1`, `nvidia/grace`<br/><span class="software-cpu-amd">AMD</span>: `zen2`, `zen3`, `zen4`, `zen5`<br/><span class="software-cpu-intel">Intel</span>: `haswell`, `skylake_avx512`, `sapphirerapids`, `icelake`, `cascadelake`<br/>|*(none)*|<span class="software-eessi-version-202506">2025.06</span>|`SDL2_image/2.8.8-GCCcore-14.3.0`|