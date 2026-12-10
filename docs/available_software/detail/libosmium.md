---
json_ld:
  '@context': https://schema.org
  '@type': SoftwareApplication
  applicationCategory: DeveloperApplication
  description: "A fast and flexible C++ library for working with OpenStreetMap data.\n\
    \ The Osmium Library has extensive support for all types of OSM entities:\n nodes,\
    \ ways, relations, and changesets.\n It allows reading from and writing to OSM\
    \ files in XML and PBF formats, including change files and full history files.\n\
    \ Osmium can store OSM data in memory and on disk in various formats and using\
    \ various indexes.\n Its easy to use handler interface allows you to quickly write\
    \ data filtering and conversion functions.\n Osmium can create WKT, WKB, OGR,\
    \ GEOS and GeoJSON geometries for easy conversion into many GIS formats\n and\
    \ it can assemble multipolygons from ways and relations."
  license: Not confirmed
  name: libosmium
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
  softwareVersion: '[''2.22.0'']'
  url: https://osmcode.org/libosmium/
---
# libosmium


A fast and flexible C++ library for working with OpenStreetMap data.
 The Osmium Library has extensive support for all types of OSM entities:
 nodes, ways, relations, and changesets.
 It allows reading from and writing to OSM files in XML and PBF formats, including change files and full history files.
 Osmium can store OSM data in memory and on disk in various formats and using various indexes.
 Its easy to use handler interface allows you to quickly write data filtering and conversion functions.
 Osmium can create WKT, WKB, OGR, GEOS and GeoJSON geometries for easy conversion into many GIS formats
 and it can assemble multipolygons from ways and relations.

<small>homepage: </small><span class="software-link">[https://osmcode.org/libosmium/](https://osmcode.org/libosmium/)</span>

## Available installations


|libosmium version|Supported CPU targets|Supported GPU targets|EESSI version|Module|
| --- | --- | --- | --- | --- |
|2.22.0|`generic`: `aarch64`, `x86_64`<br/><span class="software-cpu-arm">Arm</span>: `a64fx`, `neoverse_n1`, `neoverse_v1`, `nvidia/grace`<br/><span class="software-cpu-amd">AMD</span>: `zen2`, `zen3`, `zen4`, `zen5`<br/><span class="software-cpu-intel">Intel</span>: `haswell`, `skylake_avx512`, `sapphirerapids`, `icelake`, `cascadelake`<br/>|*(none)*|<span class="software-eessi-version-202506">2025.06</span>|`libosmium/2.22.0-foss-2025b`|