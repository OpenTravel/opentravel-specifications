# OpenTravel Specifications

This repository contains published OpenTravel specifications for two compatibility families. Choose the family and release supported by your integration.

| Family | Publications |
| --- | --- |
| OTA 1.0 | XML message schemas and accompanying release material. [Browse OTA 1.0 releases](object-model/OTA1.0/releases/) |
| OTA 2.0 | Object Suite publication artifacts, including XML and JSON schemas and service contracts where available. The historical OTA 2.0 publications are incremental. [Browse OTA 2.0 releases](object-model/OTA2.0/releases/) |

The repository also carries independently published [OpenTravel code lists](CodeLists/).

## Release paths

The release directories moved under `object-model/`. The release names and paths within each release were preserved.

| Previous prefix | Current prefix |
| --- | --- |
| `OTA1.0/<release>/` | `object-model/OTA1.0/releases/<release>/` |
| `OTA2.0/<release>/` | `object-model/OTA2.0/releases/<release>/` |

Use the pre-migration revision when a reference needs the original path. [Archived OTA 1.0 paths](https://github.com/OpenTravel/opentravel-specifications/tree/28dcc880acf2d22a8a5e93d20174971080b6846c/OTA1.0) · [Archived OTA 2.0 paths](https://github.com/OpenTravel/opentravel-specifications/tree/28dcc880acf2d22a8a5e93d20174971080b6846c/OTA2.0)

## OTA 2.0 authored libraries

The [source directory](object-model/OTA2.0/source/) is reserved for the authored OTA 2.0 model. Public release of the source libraries requires explicit approval from the OpenTravel Board and a Board-endorsed open-source license. Use a separately supplied local snapshot when working with the [OpenTravel Object Modeler](https://github.com/OpenTravel/opentravel-tools/tree/main/apps/object-modeler).

## Contributing

For a specification question or correction, include the compatibility family, release, and affected file or message. [Open an issue](https://github.com/OpenTravel/opentravel-specifications/issues/new) · [Contribution guide tracking issue](https://github.com/OpenTravel/opentravel-specifications/issues/1)
