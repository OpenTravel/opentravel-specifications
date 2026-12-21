# OpenTravel 2.0 2026A Object Suite Release Notes

## Publication contents

The 2026A publication includes XML and JSON compiler output, object documentation, a library version chart, and assigned examples. These release notes describe changes for implementers upgrading from the 2020A Object Suite.

- [`OpenTravel_2.0_2026A_XML_Compiler_Output`](./OpenTravel_2.0_2026A_XML_Compiler_Output/) contains XSDs, SOAP services and WSDL files, OpenAPI output, and shared model documentation.
- [`OpenTravel_2.0_2026A_JSON_Compiler_Output`](./OpenTravel_2.0_2026A_JSON_Compiler_Output/) contains JSON schemas and OpenAPI and Swagger contracts with their local dependencies and examples.
- [`library-versions.csv`](./library-versions.csv) lists the library versions and their source paths. [`manifest.json`](./manifest.json) lists the build inputs and file checksums.
- [`example-manifest.json`](./example-manifest.json) assigns the checked [examples](./review-examples/) to their schemas and, for JSON, to their named definitions. The other generated examples are serialization illustrations.

### Published schemas and model documentation

- [XML schemas](./OpenTravel_2.0_2026A_XML_Compiler_Output/schemas/)
- [JSON schemas](./OpenTravel_2.0_2026A_JSON_Compiler_Output/json/)
- [Model documentation](./OpenTravel_2.0_2026A_XML_Compiler_Output/documentation/)

### API contracts

| Resource | OpenAPI | Swagger |
| --- | --- | --- |
| `HotelDescriptiveContentResource` | [OpenAPI 3.2.1](./OpenTravel_2.0_2026A_JSON_Compiler_Output/openapi/HospitalityContent_HotelDescriptiveContentResource/v2_0_0/HotelDescriptiveContentResource_2_0_0.openapi) | [Swagger 2.0](./OpenTravel_2.0_2026A_JSON_Compiler_Output/swagger/HospitalityContent_HotelDescriptiveContentResource/v2_0_0/HotelDescriptiveContentResource_2.swagger) |
| `FacilityResource` | [OpenAPI 3.2.1](./OpenTravel_2.0_2026A_JSON_Compiler_Output/openapi/HospitalityFacility_FacilityResource/v2_0_0/FacilityResource_2_0_0.openapi) | [Swagger 2.0](./OpenTravel_2.0_2026A_JSON_Compiler_Output/swagger/HospitalityFacility_FacilityResource/v2_0_0/FacilityResource_2.swagger) |
| `HospitalityOffersResource` | [OpenAPI 3.2.1](./OpenTravel_2.0_2026A_JSON_Compiler_Output/openapi/HospitalityOffers_HospitalityOffersResource/v2_0_0/HospitalityOffersResource_2_0_0.openapi) | [Swagger 2.0](./OpenTravel_2.0_2026A_JSON_Compiler_Output/swagger/HospitalityOffers_HospitalityOffersResource/v2_0_0/HospitalityOffersResource_2.swagger) |

## Modified libraries

- `CodeList` provides enumerations shared across libraries. `Common` provides shared objects such as `Company`, `Person`, and `AmountPercent`.
- `Order` models offers, orders, and their terms. `Organization` defines cross-industry organization and facility objects. `OrganizationHospitality` defines lodging properties, facilities, and hotel policies.
- `Product` covers sellable products and journeys. `Hospitality` covers lodging products, including `RoomStay`, `RoomRate`, and `RatePlan`. Consult the version chart for the exact versions in the publication.

## Significant model updates

The Optimizing Lodging Content for the Distribution Ecosystem HTNG workgroup included participants from HTNG, OpenTravel, and HEDNA. Its lodging content work informed corresponding updates to the OpenTravel 2.0 Object Suite.

### Common

- Sustainability. `Energy` includes `geothermalInd`, `hydroEnergyInd`, and `wasteToEnergyInd`. `PowerUsage` can describe the percentage for a given energy source. `Recycling` adds `wasteToEnergyGenerationInd` and `compostingInd`. `EnvironmentalImpact` can carry contact information and a `WasteFootprint` with total waste, the waste diversion rate, and the unit of measure. `Certification` includes a rating and rating symbol.
- Alternate geolocation. In `AlternateGeolocation`, the required `Name` field identifies the alternate location system and the required `PositionCode` carries its string identifier. `URL` is optional. `RelativePosition` can include multiple alternate geolocations.
  - [what3words](https://en.wikipedia.org/wiki/What3words) — three-word address.
  - [Plus codes (Open Location Code)](https://en.wikipedia.org/wiki/Open_Location_Code) — location code.
  - [GERS](https://overturemaps.org/gers/) (Global Entity Reference System) — place ID.
  - [H3](https://h3geo.org/docs/) — hierarchical geospatial cell index.
- Multimedia. `MultimediaDetails` includes `dimensionCategory` and `sortOrder`. The `Video` summary and detail facets include `uRL_Caption`.
- Fees and dress codes. `FeeSchedule` represents refundable status, quantity, minimum and maximum days, a charging unit, and a currency amount. `DressCode` can specify a code from `DressCode_Enum`.
- FAQs. `Common` 6 defines `FAQ` and `FAQ_Detail` for reuse across domains. An `FAQ` can specify a locale and include `FAQ_Detail`. The detail requires `Question` and `Answer` and supports an optional category, sort order, removal indicator, and up to 5,000 `DisplayDateRange` entries. The `FAQ` objects are new to the 2026A Object Suite. In XML, use the [Common 6 namespace](http://www.opentravel.org/OTM/Common/v6) for the `FAQ` subtree.
  In JSON, use `Common_6.schema.json#/definitions/FAQ` and `Common_6.schema.json#/definitions/FAQ_Detail`, and import `Common` 6 where these objects are used.

### CodeList

- `UnitConfigurationType_Enum`, `GuestReviewsRatingCategory_Enum`, and `DressCode_Enum` are open enumerations. `WhenCollected_Enum` is closed and contains `At time of booking` and `On property`.
- External `CodeList` alignment. The descriptive and error-code workbook is maintained separately from the OTA 2.0 model enumerations, and some code-table labels also appear as model enum values. For example, the November 24, 2026 workbook lists `Living room`, `Kitchen`, `Maids room` and `Office` under Unit Configuration Type (`UCT`), in addition to `Bedroom`, `Bathroom` and `Family room`. The 2026A `UnitConfigurationType_Enum` contains `Bedroom`, `Bathroom` and `Family room` as named values and supports the open-enumeration `Other_` extension mechanism. Additional values may be represented using `Other_` and the extension field where agreed between trading partners. See the [latest published CodeList](https://opentravel.org/download-code-list/).
- CodeList 2.0 XML literal encoding. The `Business center is wheelchair accessible` and `Virtual card` enumeration values have had an extraneous `U+00C2` character removed before `U+00A0`. Consumers matching the former literal values exactly may need to update their mappings.

### Organization

- `Restaurant` can include a `DressCode`.

### OrganizationHospitality

- Guest reviews. `HotelDescriptiveContent` can carry `GuestReview` entries. `GuestRatings` can identify a data source and recommendation percentage and contain individual `GuestRating` entries. An individual rating can carry a numeric rating, maximum rating, review count, text highlights, and a review category code.
- Guest rooms. `GuestRoom` can have multiple `UnitConfiguration` entries. Each entry can specify a quantity and a `TypeOfRoom` element using `UnitConfigurationType_Enum`.
- FAQs in hotel content. `HotelDescriptiveContent` can carry multiple `FAQ` entries using the `Common` 6 `FAQ` definition.
- Rate plans. `HotelDescriptiveContent` can carry `RatePlan` entries with a name, code, and descriptions.
- Pet fees. `PetPolicy` can contain zero to 5,000 `Common` `FeeSchedule` entries. In JSON, use the `FeeSchedule` array. In XML, use repeated `Common` 6 `FeeSchedule` elements. When upgrading from 2020A, review `CurrencyAmount`, `refundableInd` and `ChargeUnit` within each schedule when mapping the former `NonRefundableFee` and `ChargeFrequency` fields.
- Dress codes. `Recreation` and `RecreationFeature` can each include a `DressCode`.

## Messages and resources

- `HotelDescriptiveContentResource` packages `Get`, `Notification`, and `Query`. These operations cover retrieving hotel descriptive content, pushing content, and querying specific content such as room or policy information.
- `HospitalityOffersResource` packages `FindSinglePropertyOffers` and `FindMultiPropertyOffers`.
- `FacilityResource` packages `FindHospitalityAvailability`, `RetrieveHospitalityAvailability`, and `HospitalityFacilitySearch`.
- The XML services folder includes `Ground`, `Golf`, `OrganizationGolf`, and `Order` WSDLs. Use the packaged endpoint lists and contracts to identify the supported operations.

- Embedded `Site`. `Facility` and `HospitalityOffers` embedded OpenAPI and Swagger definitions use `BasicPropertyInfo` for `Site`, `SiteSummary`, and `SiteDetail` in 2026A. These embedded definitions expose the `BasicPropertyInfo` fields and facets.

## Known issues

The following known limitations apply to the 2026A release. Corrections are planned for the next iteration.

- Common 6 cancellation deadline ([issue #12](https://github.com/OpenTravel/opentravel-specifications/issues/12)). `CancelPenalty` references the abstract `Common` 6 `Deadline` element and type. The packaged XML schemas provide no usable direct concrete alternative for that choice, and the generated `DeadlineShared` example fails validation. The optional cancellation deadline cannot be represented through this XML contract as packaged. The model correction and corresponding validation examples are deferred to the next iteration.

- Historical XML namespace compatibility ([issue #13](https://github.com/OpenTravel/opentravel-specifications/issues/13)). Three retained-version qualified XML names (QNames) differ from the archived 2020A Object Suite. The following namespace suffixes are relative to the [OpenTravel OTM namespace base](http://www.opentravel.org/OTM). Each element retains its local name.

  - Common 5.0 `CancelPenalty.Deadline`: `/order/v4` to `/Common/v5`.
  - Common 5.0 `Occupancy.RoomOccupancy`: `/product/hospitality/v2` to `/Common/v5`.
  - Hospitality 2.0 `HospitalityOffers.ReferenceListProduct`: `/Common/v5` to `/product/v5_1`.

  Consumers using the archived namespaces may encounter validation or mapping changes despite the retained library version numbers. Restoration or versioning of the affected contracts and an approved migration map are deferred to the next iteration.

## Package generation and verification

The 2026A artifacts were generated from the authored libraries using the OpenTravel Object Modeler and OpenTravel compiler. The package includes resolved local XML and JSON references, including the `TargetSystem.extension` reference to `OTM_BuiltIns.schema.json#/definitions/String_EnumExtension`, and enforces finite occurrence limits in XML, JSON and embedded REST definitions.

The package passed all 188 XSD compilations, 131 JSON Schema metaschema checks, 18 OpenAPI and Swagger document checks, and eight designated XML/JSON examples. The package manifest records build inputs and file checksums.

Java XML validation. `FAQ` display date ranges and pet fee schedules each support 0 to 5,000 entries in XML and JSON in 2026A. All 188 included XSDs compile with Java 17 JAXP using default secure-processing limits and with libxml2. Both fields accept 5,000 entries and reject larger collections.

## Implementation resources

Use the model documentation and the assigned schemas for the exact field names, types, and occurrences. The OpenTravel Alliance website provides specification and code-list downloads. Fields typed `OTA_Code` refer to the relevant descriptive or error-code table. Named `CodeList` enumerations are defined in the OTA 2.0 model and expressed in the published schemas.

[OpenTravel CodeList downloads](https://opentravel.org/download-code-list/)

Before adopting 2026A, review the known compatibility issues and validate your implementation payloads against the selected published schemas.

## Tool changes

The following tools accompany the 2026A release and support browsing published specifications, model authoring and development with coding agents.

| Tool | Capabilities and status | Resources |
| --- | --- | --- |
| **OpenTravel Object Model Explorer** | Browse OTA 1.0 and OTA 2.0 in a web browser, inspect objects and schema definitions, follow type references, and download published schemas. It supports GitHub-hosted publications and compatible local model folders. | [Hosted Explorer](https://opentravel.github.io/opentravel-tools/explorer/)<br>[User guide](https://github.com/OpenTravel/opentravel-tools/blob/main/apps/object-model-explorer/docs/user-guide.md) |
| **OpenTravel Object Modeler** | A local editing preview for authors working with approved model snapshots. Modelers can create and compare drafts, document use cases, link changes to GitHub issues, prepare pull requests, and generate and assess publication candidates and draft release notes. Authors are encouraged to try the preview and provide feedback. | [Setup and documentation](https://github.com/OpenTravel/opentravel-tools/tree/main/apps/object-modeler) |
| **API description tooling** | The 2026A publication includes twelve OpenAPI 3.2.1 JSON descriptions across its XML and JSON compiler-output profiles, in embedded and companion-schema layouts. Swagger 2.0 contracts are also included. The new Modeler supports generating OpenAPI 3.2.1 JSON descriptions from authored libraries. Companion JSON Schemas retain their declared dialect. | [OpenAPI exporter](https://github.com/OpenTravel/opentravel-tools/pull/6)<br>[OpenAPI 3.2.1](https://spec.openapis.org/oas/v3.2.1.html) |
| **OpenTravel Object Model plugin and Agent Skills** | Five portable skills help coding agents search and inspect authored OTA 2.0 models and published OTA 1.0 and OTA 2.0 schemas. They also resolve REST and SOAP operations and validate payloads where compatible operation contracts are available, and assess OTA 2.0 release candidates. For OTA 1.0 schema search and inspection, supply an extracted publication. The bundled plugin has been validated with Codex and Claude Code. Individual skills and the shared Python CLI can also be used with GitHub Copilot, Cursor, Antigravity, Kiro and other compatible agent harnesses. The skills require access to the relevant publication or approved model snapshot. | [Plugin and installation guide](https://github.com/OpenTravel/opentravel-tools/tree/main/plugins/opentravel-object-model)<br>[Agent skills](https://github.com/OpenTravel/opentravel-tools/tree/main/skills) |
| **DEx** | DEx is entering maintenance mode. The Explorer supports browsing published specifications and the Modeler preview supports local model authoring. Editors with access to the authored libraries can continue using existing DEx installations as a fallback during the transition, following the agreed issue-based contribution workflow. The complete authored model remains access-controlled pending a separate publication decision. | [DEx transition guidance](https://github.com/OpenTravel/opentravel-tools/blob/main/apps/object-modeler/docs/dex-transition-pilot.md) |

The OpenTravel Tools code and documentation are distributed under Apache License 2.0, with attribution to [inHotel](https://inhotel.io) for the contributed Explorer, Modeler and AI agent plugin software. The specifications and model data retain their applicable terms.

[Tools repository and license](https://github.com/OpenTravel/opentravel-tools)

## How to contribute

| Contribution | Guidance | Links |
| --- | --- | --- |
| **Model change requests** | Contributors can use the GitHub model-change form to describe a business need, affected edition, expected behavior and an example where available. Linked issues and pull requests make decisions and changes traceable through review and publication. | [Model-change form](https://github.com/OpenTravel/opentravel-specifications/issues/new?template=model-change.yml) |
| **Contribute to the tools** | Developers are encouraged to submit pull requests with fixes, improvements, tests and documentation for the new tools in the OpenTravel Tools repository. | [Tooling pull requests](https://github.com/OpenTravel/opentravel-tools/pulls) |
| **Report issues with the 2026A release** | Report issues with published specifications, schemas, API contracts, examples or release documentation in the specification issue tracker, and issues with the Explorer, Modeler, plugin, Agent Skills or other tooling in the tooling issue tracker. Include the affected release or tool version, the relevant file, object or operation, expected and actual behavior, and a reproducible example where possible. | [Specification issues](https://github.com/OpenTravel/opentravel-specifications/issues)<br>[Tooling issues](https://github.com/OpenTravel/opentravel-tools/issues) |
