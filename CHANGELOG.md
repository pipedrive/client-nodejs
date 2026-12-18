# Changelog
All notable changes to this project will be documented in this file.

The Changelog file gives an overview of all of the notable changes affecting the project.
The file format of it is based on [Keep a Changelog](http://keepachangelog.com/en/1.0.0/), and the project adheres to [Semantic Versioning](http://semver.org/spec/v2.0.0.html).

For public Changelog covering all changes done to Pipedrive’s API, webhooks and app extensions platforms, see [public Changelog](https://pipedrive.readme.io/docs/changelog) with discussion area in [Developers Community](https://devcommunity.pipedrive.com/c/documentation/changelog/19).

## [Unreleased]

## [43.0.2] - 2026-12-18
### Fixed
- Fixed a grammar typo ("a organization" → "an organization") in the summary and description of `DELETE /api/v2/organizations/{id}` and `PATCH /api/v2/organizations/{id}`, and in the summary of `GET /api/v2/organizations/{id}`

## [43.0.1] - 2026-12-18
### Changed
- The `custom_fields` description of the `POST` and `PATCH` request bodies of `/api/v2/deals`, `/api/v2/persons`, `/api/v2/organizations` and `/api/v2/activities` now lists the accepted value format per custom field type (for example an array of option IDs for `set`, an object with `value` and `currency` for `monetary`, an object with `value` for `address`, and 255 characters at most for `varchar`) and says unknown keys are rejected. Responses keep the previous description
- The `type` description of the `POST /api/v2/activities` and `PATCH /api/v2/activities/{id}` request bodies now says it must be the case-sensitive `key_string` of an active activity type, and that deactivated types are rejected
- The `value` description of the organization `address` and person `postal_address` objects now says to send `value` with the full address whenever you set an address, because the components are rejected without it. In the `PATCH /api/v2/organizations/{id}` and `PATCH /api/v2/persons/{id}` request bodies it also says that an empty object `{}` clears the address instead, and that the whole address is replaced, so components left out are cleared
- The `probability` description of the `PATCH /api/v2/deals/{id}` request body now says it can only be sent when deal probability is enabled for the deal's pipeline

## [43.0.0] - 2026-12-18
### Changed
- Breaking: request fields of `PATCH /api/v2/organizations/{id}` and `PATCH /api/v2/persons/{id}` that the API already rejects `null` for with a 400 are no longer marked `nullable`, so the Node.js SDK types narrow from nullable `T | null` to non-nullable `T`:
  - `address`, `website`, `linkedin`, `industry`, `annual_revenue` and `employee_count` in the `PATCH /api/v2/organizations/{id}` request body
  - `postal_address` in the `PATCH /api/v2/persons/{id}` request body
- The `address` and `postal_address` descriptions of those request bodies now say to send an empty object `{}` to clear the address. Responses and the `POST` request bodies are unchanged

## [42.1.0] - 2026-12-18
### Added
- Added `update_user_id` field to the activity object returned by `GET /api/v2/activities`, `GET /api/v2/activities/{id}`, `POST /api/v2/activities` and `PATCH /api/v2/activities/{id}`. It is the ID of the user who last updated the activity and can be `null`

## [42.0.0] - 2026-12-18
### Added
- Added the `converted` query parameter to `GET /v1/leads` and `GET /v1/leads/archived` to also return leads that were converted to a deal
- Added the `deal_id` field (the deal the lead was converted to, `null` unless converted) to lead responses of `GET /v1/leads`, `GET /v1/leads/archived`, `POST /v1/leads`, `GET /v1/leads/{id}` and `PATCH /v1/leads/{id}`

## [41.0.1] - 2026-12-18
### Fixed
- The `custom_fields` query parameter description of v2 deals, activities, persons, organizations and products endpoints no longer lists placeholder examples, which callers were copying into requests. It now says only existing custom field keys are accepted and to omit the parameter to get all custom fields

## [41.0.0] - 2026-12-18
### Changed
- Breaking: request schemas now match the limits the API already enforces, so values the API rejected with a 400 now fail SDK validation or typing instead:
  - `status` in the `POST /api/v2/deals` and `PATCH /api/v2/deals/{id}` request bodies is an enum of `open`, `won` and `lost` instead of a free string, so the Node.js SDK types it as a string union
  - `probability` in the `POST /api/v2/deals` and `PATCH /api/v2/deals/{id}` request bodies is limited to 0-100, `title` to 1-255 characters and `lost_reason` to 255 characters
  - In the `POST /api/v2/activities` and `PATCH /api/v2/activities/{id}` request bodies: `subject` is limited to 1-255 characters, `note` to 1-100000, `public_description` to 10000, `lead_id` to exactly 36 characters, `due_time` must be `H:MM` or `HH:MM` (hour 0-23), `duration` must be `H:MM` (up to 4 hour digits), and `owner_id`, `deal_id`, `org_id`, `project_id`, `priority` and `outcome` must be positive
  - `org_id` in the `POST /api/v2/persons` and `PATCH /api/v2/persons/{id}` request bodies and `owner_id` of `GET /api/v2/activities` must be positive
  - `term` of the v2 search endpoints must have at least 1 character, and `person_id` and `organization_id` of `GET /api/v2/deals/search`, `GET /api/v2/leads/search`, `GET /api/v2/persons/search` and `GET /api/v2/projects/search` must be positive
- Breaking (TypeScript): request fields that the API accepts `null` for are now marked `nullable: true`, so the Node.js SDK types them `T | null`:
  - `subject`, `deal_id`, `lead_id`, `org_id`, `project_id`, `due_time`, `duration`, `busy`, `location`, `participants`, `attendees`, `public_description`, `note` and `priority` in the `POST /api/v2/activities` and `PATCH /api/v2/activities/{id}` request bodies
  - `probability` in the `PATCH /api/v2/deals/{id}` request body
  - `org_id` in the `POST /api/v2/persons` and `PATCH /api/v2/persons/{id}` request bodies
### Added
- `next_activity_date` is accepted in `include_fields` of `GET /api/v2/deals`, `GET /api/v2/deals/archived` and `GET /api/v2/deals/{id}`
### Fixed
- Removed the `maxLength: 100` of `term` in `GET /api/v2/itemSearch/field`; the search service sets no maximum for it
- Clarified parameter formats and limits that callers often get wrong (descriptions only):
  - `updated_since` and `updated_until` in `GET /api/v2/deals`, `GET /api/v2/deals/archived`, `GET /api/v2/activities`, `GET /api/v2/persons` and `GET /api/v2/organizations`, and `updated_since` in `GET /v1/notes`, must be RFC3339 without fractional seconds, e.g. `2025-01-01T10:20:00Z`
  - `archive_time`, `close_time`, `won_time` and `lost_time` in the `POST /api/v2/deals` and `PATCH /api/v2/deals/{id}` request bodies use the same RFC3339 format; `archive_time` was wrongly documented as `YYYY-MM-DD HH:MM:SS`
  - `custom_fields` query parameter of v2 deals, activities, persons, organizations and products endpoints: values must be existing custom field keys, placeholders such as `none` are rejected, and omitting it returns all custom fields
  - `include_fields` of `GET /api/v2/deals`, `GET /api/v2/activities`, `GET /api/v2/persons` and `GET /api/v2/organizations` (and their `/{id}` endpoints) accepts only the listed extra fields; regular fields are always returned
  - `status` of `GET /api/v2/deals` and `GET /api/v2/deals/archived` lists its allowed values; omit it to get all not deleted deals
  - `type` in the `POST /api/v2/activities` and `PATCH /api/v2/activities/{id}` request bodies must be an activity type `key_string`, such as `call`, not a display name
  - `done` of `GET /api/v2/activities` takes `true` or `false`
  - `due_time` and `duration` in the `POST /api/v2/activities` and `PATCH /api/v2/activities/{id}` request bodies state their formats, `H:MM` or `HH:MM` (24-hour) and `H:MM`, in their descriptions
  - `term` of the v2 search endpoints, except `GET /api/v2/itemSearch/field`, is limited to 100 characters
  - `pinned_to_lead_flag`, `pinned_to_deal_flag`, `pinned_to_organization_flag`, `pinned_to_person_flag`, `pinned_to_project_flag` and `pinned_to_task_flag` in the `POST /v1/notes` and `PUT /v1/notes/{id}` request bodies pin or unpin the note and take the number `1` or `0`; they were described as results filters. There is no `pinned_flag` field

## [40.0.0] - 2026-12-18
### Added
- Added the Deal product fields v2 API to manage the schema of deal products (products attached to deals):
  - `GET /api/v2/dealProductFields` and `POST /api/v2/dealProductFields`
  - `GET /api/v2/dealProductFields/{field_code}`, `PATCH /api/v2/dealProductFields/{field_code}` and `DELETE /api/v2/dealProductFields/{field_code}`
  - `POST /api/v2/dealProductFields/{field_code}/options`, `PATCH /api/v2/dealProductFields/{field_code}/options` and `DELETE /api/v2/dealProductFields/{field_code}/options`
- Documented deal product custom fields in the v2 Deal products API:
  - `custom_fields` object in the request bodies of `POST /api/v2/deals/{id}/products`, `POST /api/v2/deals/{id}/products/bulk` and `PATCH /api/v2/deals/{id}/products/{product_attachment_id}` and in deal product responses
  - `custom_fields` query parameter on `GET /api/v2/deals/{id}/products` and `GET /api/v2/deals/products`

## [39.0.0] - 2026-12-17
### Changed
- Breaking (TypeScript): the response fields listed under Fixed are now typed `T | null` in the Node.js SDK, so TypeScript code compiled with `strictNullChecks` must handle `null` where it reads them.
### Fixed
- Marked response fields that can be `null` as `nullable: true` in Activities, ActivityTypes, Persons, Projects and ProjectTemplates endpoints (v1):
  - `subject`, `conference_meeting_client`, `conference_meeting_url`, `conference_meeting_id`, `update_user_id`, `source_timezone`, `deal_id`, `person_id`, `org_id`, `location`, `public_description` and all `location_*` subfields of activity items in `GET /v1/projects/{id}/activities`. `deal_id`, `person_id`, `org_id`, `location`, `public_description`, `note`, `subject`, `conference_meeting_client`, `conference_meeting_url`, `conference_meeting_id`, `reference_type`, `reference_id`, `last_notification_time`, `last_notification_user_id`, `notification_language_id`, `update_user_id`, `source_timezone`, `rec_rule`, `rec_rule_extension`, `rec_master_activity_id`, `calendar_sync_include_context`, `org_name`, `person_name` and `deal_title` are nullable in activity items in `GET /v1/recents`
  - `color` and `update_time` of activity types in `GET /v1/activityTypes`, `POST /v1/activityTypes`, `PUT /v1/activityTypes/{id}`, `DELETE /v1/activityTypes/{id}` and `GET /v1/recents`
  - `first_name` of person items in `PUT /v1/persons/{id}/merge`, `GET /v1/deals/{id}/participants`, `POST /v1/deals/{id}/participants` and `GET /v1/recents`, and `org_id` of person items in `PUT /v1/persons/{id}/merge` and `GET /v1/recents`
  - `description`, `start_date`, `end_date`, `labels`, `archive_time`, `deal_ids`, `org_id` and `person_id` of projects in `GET /v1/projects`, `POST /v1/projects`, `GET /v1/projects/{id}`, `PUT /v1/projects/{id}` and `POST /v1/projects/{id}/archive`. `description`, `start_date`, `end_date` and `labels` share their schema with the `POST /v1/projects` and `PUT /v1/projects/{id}` request bodies, so only they are shown as nullable there too; both requests accept `null` for them. `deal_ids`, `org_id` and `person_id` are nullable in responses only; the request bodies are unchanged for them. In the Node.js SDK, `ProjectAllOf1` is now used only by `Project` (with `deal_ids`, `org_id` and `person_id` nullable), and `AddProjectRequest` and `UpdateProjectRequest` use the new `AddProjectRequestAllOf1` type instead; their properties are unchanged
  - `phase_id` and `group_id` of plan items in `GET /v1/projects/{id}/plan`, `PUT /v1/projects/{id}/plan/activities/{activityId}` and `PUT /v1/projects/{id}/plan/tasks/{taskId}`
  - `description` of project templates in `GET /v1/projectTemplates` and `GET /v1/projectTemplates/{id}`
- Marked response fields that can be `null` as `nullable: true` in Activities, Persons, Projects and ProjectTemplates endpoints (v2):
  - `subject`, `creator_user_id`, `update_time`, `due_date`, `conference_meeting_client`, `conference_meeting_url`, `conference_meeting_id`, `public_description`, `priority`, `note` and the `name`, `status`, `person_id` and `user_id` of `attendees` in `GET /api/v2/activities`, `POST /api/v2/activities`, `GET /api/v2/activities/{id}` and `PATCH /api/v2/activities/{id}`
  - `org_id`, `notes`, `birthday` and `job_title` in `GET /api/v2/persons`, `POST /api/v2/persons`, `GET /api/v2/persons/{id}` and `PATCH /api/v2/persons/{id}`
  - `description`, `start_date` and `end_date` in `GET /api/v2/projects`, `POST /api/v2/projects`, `GET /api/v2/projects/archived`, `GET /api/v2/projects/{id}`, `PATCH /api/v2/projects/{id}` and `POST /api/v2/projects/{id}/archive`
  - `description` in `GET /api/v2/projectTemplates` and `GET /api/v2/projectTemplates/{id}`

## [38.2.0] - 2026-12-17
### Added
- Documented the `first_name` and `last_name` body parameters for `POST /api/v2/persons` and `PATCH /api/v2/persons/{id}`. Neither endpoint accepts them together with `name`. On `POST`, send both; one of them can be an empty string. On `PATCH`, you can send just one; the other keeps its current value. Separate first and last names are saved as given, without automatic name splitting.
### Changed
- `name` is no longer marked as required in the `POST /api/v2/persons` request body, because `first_name` and `last_name` can be sent instead.

## [38.1.0] - 2026-12-17
### Fixed
- Fixed the v2 Deals schemas to match real API behavior:
  - Changed `probability` from `number` to `integer` in `deals` endpoints
  - Marked optional fields as nullable in the `POST /api/v2/deals` request body: `owner_id`, `pipeline_id`, `stage_id`, `currency`, `is_archived`, `status`, `probability`, `lost_reason`, `visible_to`, `close_time`, `won_time`, `lost_time`, `expected_close_date`, and `label_ids`

## [38.0.0] - 2026-12-17
### Added
- Documented activity custom fields in the v2 Activities API:
  - `custom_fields` object in the request bodies of `POST /api/v2/activities` and `PATCH /api/v2/activities/{id}` and in activity responses
  - `custom_fields` and `include_option_labels` query parameters on `GET /api/v2/activities` and `GET /api/v2/activities/{id}`
  - `ui_visibility.show_in_activity_types` (availability of a custom field per activity type) on `GET /api/v2/activityFields` and `GET /api/v2/activityFields/{field_code}`
- Documented the `required_on_creation` and `required_on_completion` rules (per activity type) on `GET /api/v2/activityFields` and `GET /api/v2/activityFields/{field_code}`. They are returned when requested via the `include_fields` query parameter.

## [37.0.0] - 2026-11-25
### Added
- Documented new `track_open` and `track_click` fields on the Person object (enum: `no_preference_set`, `consent_given`, `consent_declined`). They are returned and accepted only if the company has the "Email tracking consent" setting enabled.
### Changed
- Updated v2 Persons endpoints to include the new fields: `GET /api/v2/persons`, `GET /api/v2/persons/{id}`, `POST /api/v2/persons` and `PATCH /api/v2/persons/{id}`. The `include_fields` query parameter now also accepts `track_open` and `track_click`.
- Added `email_tracking_preference_change` to the possible values of the `items` query parameter of `GET /v1/persons/{id}/flow` and `GET /v1/deals/{id}/flow`, and updated the description of `GET /v1/personFields` (`getPersonFields`) to mention the new fields.

## [36.4.0] - 2026-11-25
### Added
- Documented new `track_open` and `track_click` fields on the Person object (enum: `no_preference_set`, `consent_given`, `consent_declined`). They are returned and accepted only if the company has the "Email tracking consent" setting enabled.
### Changed
- Updated v2 Persons endpoints to include the new fields: `GET /api/v2/persons`, `GET /api/v2/persons/{id}`, `POST /api/v2/persons` and `PATCH /api/v2/persons/{id}`. The `include_fields` query parameter now also accepts `track_open` and `track_click`.
- Added `email_tracking_preference_change` to the possible values of the `items` query parameter of `GET /v1/persons/{id}/flow` and `GET /v1/deals/{id}/flow`, and updated the description of `GET /v1/personFields` (`getPersonFields`) to mention the new fields.

## [36.3.1] - 2026-11-06
### Fixed
- Corrected the `is_deleted` field in the request body of `PATCH /api/v2/deals/{id}`: it is only used to restore a deleted deal and accepts only `false`
- Removed the `is_deleted` field from the request body of `POST /api/v2/deals`, as it is not applicable when creating a deal
- Documented the maximum length of 100 characters for the `term` query parameter in the search endpoints: `/api/v2/deals/search`, `/api/v2/persons/search`, `/api/v2/organizations/search`, `/api/v2/products/search`, `/api/v2/leads/search`, `/api/v2/projects/search`, `/api/v2/itemSearch`, `/api/v2/itemSearch/field`

## [36.3.0] - 2026-11-06
### Added
- Added optional `channel` and `channel_id` fields to the request bodies of `POST /api/v2/deals` and `PATCH /api/v2/deals/{id}`
- Added optional `origin_id` field to the request body of `POST /api/v2/deals`

## [36.2.0] - 2026-11-06
### Added
- Added optional `timezone` parameter to `GET /v1/goals/{id}/results`. Accepts an IANA timezone name (e.g. `America/Sao_Paulo`). Defaults to the timezone of the requesting user. Period boundaries are now evaluated in the specified timezone instead of UTC, making results consistent with the Insights UI.

## [36.1.2] - 2026-11-06
### Fixed
- Defined the properties of the `prices` array items in product variations (`price`, `cost`, `currency`, `direct_cost`, `notes`, plus `product_variation_id` in responses), which were previously an untyped object:
  - Responses: `GET /api/v2/products/{id}/variations`, `POST /api/v2/products/{id}/variations`, `PATCH /api/v2/products/{id}/variations/{product_variation_id}`
  - Request bodies: `POST /api/v2/products/{id}/variations`, `PATCH /api/v2/products/{id}/variations/{product_variation_id}` (`price` and `currency` are required)
- Changed the type of `archived_flag` from `number` to `integer` (still nullable, `0` or `1`) in `GET /v1/mailbox/mailThreads`, `GET /v1/mailbox/mailThreads/{id}` and `PUT /v1/mailbox/mailThreads/{id}` responses

## [36.1.1] - 2026-11-06
### Fixed
- Marked fields that can be `null` as `nullable: true` in Mailbox endpoints:
  - `draft`, `from[].linked_person_id`, `from[].linked_person_name` (and the same for `to`, `cc`, `bcc`) in `GET /v1/mailbox/mailMessages/{id}`
  - `template_id`, plus the same `draft` and participant `linked_person_id` / `linked_person_name` fields, in `GET /v1/deals/{id}/mailMessages`, `GET /v1/persons/{id}/mailMessages` and `GET /v1/organizations/{id}/mailMessages`
  - `snippet_sent`, `last_message_received_timestamp`, `archived_flag`, `drafts_parties`, `parties.to[].linked_person_id` and `parties.to[].linked_person_name` (and the same for `parties.from`) in `GET /v1/mailbox/mailThreads`, `GET /v1/mailbox/mailThreads/{id}` and `PUT /v1/mailbox/mailThreads/{id}`
  - `from[].linked_person_id` and `from[].linked_person_name` (and the same for `to`, `cc`, `bcc`) in `GET /v1/mailbox/mailThreads/{id}/mailMessages`
  - `deal_id` and `lead_id` in the `PUT /v1/mailbox/mailThreads/{id}` request body, where `null` unlinks the deal or lead

## [36.1.0] - 2026-10-21
### Added
- Every API method now has a `WithHttpInfo` variant (e.g. `getDealWithHttpInfo`) that resolves with `{ data, status, headers }`, so the HTTP status and response headers, such as rate limit headers, can be read. The existing methods are unchanged and still return only the response body.
- When a `WithHttpInfo` call fails, the rejected error keeps its usual fields and also carries `$response: { status, headers }`, so headers on error responses (e.g. `Retry-After` on a 429) are available too.
- Exported the `ApiResponse<T>` type for typing these results.
Example usage, if you want to include it:
```typescript
const { data, status, headers } = await api.getDealWithHttpInfo({ id: 1 });
console.log(headers['x-ratelimit-remaining']);
```

## [36.0.1] - 2026-10-13
### Fixed
- Fixed `nullable: true` handling for `BaseNote.deal` (`BaseNoteDealTitle`, returned by `GET /v1/notes`, `POST /v1/notes`, `GET /v1/notes/{id}`, `PUT /v1/notes/{id}`, and `GET /v1/recents`) and for the `person_id` and `org_id` fields (`DealPersonDataWithId`, `DealOrganizationDataWithId`, returned by `GET /v1/deals/archived` and `GET /v1/products/{id}/deals`)
- Fixed v2 product `prices` item schemas (`POST /api/v2/products`, `PATCH /api/v2/products/{id}`, and other v2 product endpoints) — replaced `ProductPriceBase` by explicit named schemas `ProductPrice` (responses) and `ProductPriceRequest` (add/update product request bodies) and removed `ProductPriceBase`; fields, nullability, and required properties (`price`, `currency`) are unchanged

## [36.0.0] - 2026-10-13
### Fixed
- Fixed the `sort` query parameter on `GET /v1/leads` — removed the restrictive `enum` since custom fields and sort direction are accepted
- Fixed the shared `ids` query parameter used by v2 collection endpoints — array items are now typed as `integer` instead of `string`

## [35.1.2] - 2026-10-12
### Fixed
- Fixed the `limit` query parameter on `GET /api/v2/deals/search`, `GET /api/v2/itemSearch`, `GET /api/v2/leads/search`, `GET /api/v2/organizations/search`, `GET /api/v2/persons/search`, `GET /api/v2/products/search`, and `GET /api/v2/projects/search` — the maximum value is now documented as 100 (previously 500 on most of them) and added `minimum: 1` and `maximum: 100`
- Add `minimum` and `maximum` to the shared `limit` query parameter used by the other v2 cursor-paginated endpoints

## [35.1.1] - 2026-10-12
### Fixed
- Fixed type for `status` parameter on `GET /api/v2/deals/search` endpoint

## [35.1.0] - 2026-10-12
### Added
- Added `archive_reason` field to the Lead schema, returned by `GET /v1/leads`, `GET /v1/leads/{id}`, and `GET /v1/leads/archived` — captures the reason a lead was archived
- Added `archive_reason` to the request body of `PATCH /v1/leads/{id}` — can only be set while archiving a lead in the same request, or on a lead that's already archived; it's automatically cleared when the lead is unarchived, and archiving without it returns a 400 error if a reason is required for the company

## [35.0.0] - 2026-10-12
### Fixed
- Fixed several comma-separated query parameters that were still typed as `type: string` — changed to `type: array` with `uniqueItems: true`, `style: form`, `explode: false` (integer items unless noted):
  - `ids` on the v1 delete-many endpoints (`DELETE /v1/dealFields`, `DELETE /v1/organizationFields`, `DELETE /v1/personFields`, `DELETE /v1/filters`, `DELETE /v1/productFields`)
  - `exclude` on `GET /v1/activities` (`ActivityExclude`); `ActivityTypeIdsParameter`
  - `items` on v1 activity/flow endpoints (`Items`, string items)
  - `fields`/`include_fields` on `GET /v1/leads/search` (enumerated string items)
  - `status` on `GET /api/v2/deals` (`DealStatus`, enumerated string items)
  - `ids` on `DELETE /api/v2/deals/{id}/products`
  - `fields`/`status`/`include_fields`/`item_types` parameters on `GET /api/v2/deals/search`, `GET /api/v2/itemSearch`, `GET /api/v2/leads/search`, `GET /api/v2/organizations/search`, `GET /api/v2/persons/search`, `GET /api/v2/products/search`, and `GET /api/v2/projects/search`

## [34.0.1] - 2026-10-12
### Fixed
- Added missing v2 `field_type` enum values `participants` and `attendees` for activity fields (`ActivityFieldItem`, used by `GET /api/v2/activityFields` and `GET /api/v2/activityFields/{field_code}`) and `orgs` for project fields (`ProjectFieldItem`, used by `GET /api/v2/projectFields` and `GET /api/v2/projectFields/{field_code}`) — deserializing a field with one of these types previously threw `InvalidArgumentException`

## [34.0.0] - 2026-10-09
### Fixed
- Fixed the comma-separated `include_fields` query parameter across v2 collection/detail endpoints (`GET /api/v2/activities`, `GET /api/v2/activities/{id}`, `GET /api/v2/activityFields`, `GET /api/v2/activityFields/{field_code}`, `GET /api/v2/deals`, `GET /api/v2/deals/{id}`, `GET /api/v2/dealFields`, `GET /api/v2/dealFields/{field_code}`, `GET /api/v2/organizations`, `GET /api/v2/organizations/{id}`, `GET /api/v2/organizationFields`, `GET /api/v2/organizationFields/{field_code}`, `GET /api/v2/persons`, `GET /api/v2/persons/{id}`, `GET /api/v2/personFields`, `GET /api/v2/personFields/{field_code}`, `GET /api/v2/productFields`, and `GET /api/v2/productFields/{field_code}`) that was typed as `type: string` with an enum of comma-joined value combinations despite accepting comma-separated lists — changed to `type: array` of enumerated strings with `uniqueItems: true`, `style: form`, `explode: false`
- Fixed the comma-separated `custom_fields` query parameter on v2 collection/detail endpoints (`GET /api/v2/deals`, `GET /api/v2/deals/archived`, `GET /api/v2/deals/{id}`, `GET /api/v2/organizations`, `GET /api/v2/organizations/{id}`, `GET /api/v2/persons`, `GET /api/v2/persons/{id}`, and `GET /api/v2/products`) and the `ids` query parameter on v2 collection endpoints (`GET /api/v2/activities`, `GET /api/v2/deals`, `GET /api/v2/deals/archived`, `GET /api/v2/organizations`, `GET /api/v2/persons`, and `GET /api/v2/products`) that were typed as `type: string` despite accepting comma-separated lists — changed to `type: array` of strings (`custom_fields` capped at 15 items, `ids` at 100) with `uniqueItems: true`, `style: form`, `explode: false`

## [33.9.0] - 2026-10-09
### Fixed
- Fixed `has_pic` field type in v1 deal creator schema (`DealNonStrictModeFields`, used by `GET`/`POST /v1/deals` and related endpoints) — changed from `boolean` to `integer` since the API returns `0`/`1`, not `true`/`false`
- Fixed `code` field type in v2 product search results (`GET /api/v2/products/search`) — changed from `integer` to `string` and made nullable to match actual API responses
- Fixed `value` field type in v2 deal search results (`DealSearchItem`, used by `GET /api/v2/deals/search`) — changed from `integer` to `number` and made nullable to match actual API responses
- Marked `data` nullable in `ListProductFilesResponse` (`GET /v1/products/{id}/files`)
- Marked `update_time` nullable in v2 deal, organization, person, and stage schemas (`DealItem`, `OrganizationItem`, `PersonItem`, `StageItem`)
- Marked `next_cursor` nullable in v2 cursor pagination schema, used across all v2 cursor-paginated list endpoints
- Marked several v2 activity fields nullable (`ActivityItem`): `deal_id`, `lead_id`, `person_id`, `org_id`, `project_id`, `due_time`, `duration`, `marked_as_done_time`, `location`, and all `location` address subfields (`country`, `admin_area_level_1`, `admin_area_level_2`, `locality`, `sublocality`, `route`, `street_number`, `subpremise`, `postal_code`)
- Marked v2 `OrganizationItemAddress` and `PersonItemAddress` objects and all their subfields nullable, and marked `PersonItem.picture_id` nullable
- Marked `person` nullable in v2 lead search results (`LeadSearchItem`) and `address` nullable in v2 organization search results (`OrganizationSearchItem`)

## [33.8.0] - 2026-10-09
### Fixed
- Removed `person_id` from the v2 activity request body (`POST /api/v2/activities`, `PATCH /api/v2/activities/{id}`) — the API has always rejected it as read-only, and the schema advertised it as writable; use `participants: [{ "person_id": 123, "primary": true }]` instead. `org_id` is unaffected.
- Added `required: [name]` to the v2 person create request body (`POST /api/v2/persons`) — a bare call previously reached the API instead of failing client-side.
- Reworded the `im`, `notes`, `birthday`, and `job_title` field descriptions and the `addPerson`/`updatePerson` operation descriptions (which also cover `postal_address`) to disclose that these fields 403 when contact sync isn't enabled, rather than only describing when they're present on read.

## [33.7.2] - 2026-10-09
### Changed
- Removed `deprecated: true` from LegacyTeams endpoints (`GET`/`POST /v1/legacyTeams`, `GET`/`PUT /v1/legacyTeams/{id}`, `GET`/`POST`/`DELETE /v1/legacyTeams/{id}/users`, `GET /v1/legacyTeams/user/{id}`) and updated the tag description to remove outdated deprecation notice

## [33.7.1] - 2026-10-09
### Fixed
- Fixed OAuth scopes on six v2 deal sub-resource write operations (`POST /api/v2/deals/{id}/discounts`, `PATCH`/`DELETE /api/v2/deals/{id}/discounts/{discount_id}`, `POST /api/v2/deals/{id}/installments`, `PATCH`/`DELETE /api/v2/deals/{id}/installments/{installment_id}`) that incorrectly listed `deals:read` alongside `deals:full`, copied from their sibling GET operations - these are now `deals:full` only, matching their read-write nature

## [33.7.0] - 2026-09-08
### Added
- Added `outcome` field to v1 activity schema (`ActivityObjectFragment`) and v2 activity schemas (`ActivityItem`, `ActivityRequestBody`) — documents the Activity Outcome value, enabling partner integrations to read and write Outcomes on Activities via the public API

## [33.6.2] - 2026-09-08
### Changed
- Updated Deals, Notes and Stages endpoints to document nullable fields.

## [33.6.1] - 2026-08-13
### Fixed
- Added missing `nova` value to the `app` enum returned by `GET /v1/users` in the `user_access` array — accounts with Nova enabled were returning `"app": "nova"`, a value the generated type definitions didn't account for
- Added missing `partnership` and `nova` values to the `app` field on each permission set and to the `app` query parameter (`GET /permissionSets`) — same gap for accounts with a permission set for those apps

## [33.6.0] - 2026-08-06
### Added
- Added `website`, `linkedin`, `industry`, `annual_revenue`, and `employee_count` as writable fields to v2 organization request body (`POST /api/v2/organizations`, `PATCH /api/v2/organizations/{id}`)
- Added `postal_address`, `notes`, `im`, `birthday`, and `job_title` as writable fields to v2 person request body (`POST /api/v2/persons`, `PATCH /api/v2/persons/{id}`) — these fields don't exist by default and are only created when contact sync is set up for the company
- Updated `POST /api/v2/persons` and `PATCH /api/v2/persons/{id}` descriptions to clarify that the `im`, `postal_address`, `notes`, `birthday`, and `job_title` fields require contact sync to be set up
### Fixed
- Removed `update_time` from `POST /api/v2/organizations` and `POST /api/v2/persons` request body schemas, and removed `add_time`/`update_time` from `PATCH /api/v2/organizations/{id}` and `PATCH /api/v2/persons/{id}` request body schemas — these are server-generated fields that were never meant to be accepted as input
- Added missing example values for `website`, `linkedin`, `industry`, `annual_revenue`, and `employee_count` to the v2 organization response example

## [33.5.0] - 2026-07-23
### Added
- Added `include_body` query parameter to `GET /v1/deals/{id}/mailMessages`, `GET /v1/persons/{id}/mailMessages`, and `GET /v1/organizations/{id}/mailMessages` — pass `1` to include the mail message body content in the response
- Added `body` field to `MailMessageData` schema to expose the mail message body content when `include_body=1` is used

## [33.4.3] - 2026-06-09
### Fixed
- Fixed `option_id` field type in v2 field schemas (`ActivityField`, `DealField`, `OrganizationField`, `PersonField`, `ProductField`, `ProjectField`) — changed from `integer` to `integer | string` to reflect that built-in fields use string IDs
- Removed `description` from the required fields list in `DealField` and `DealFieldItem` schemas, aligning with the rest of the v2 field schemas

## [33.4.2] - 2026-06-04
### Fixed
- Replaced dynamic imports, so now SSR is supported (ie.: NextJS with Turbopack)

## [33.4.1] - 2026-05-29
### Fixed
- Fixed double-nested response schema in `GET /api/v2/products` — `data` array items were incorrectly typed as a full response wrapper object instead of the product schema
- Added missing fields to v2 product response schema: `add_time`, `update_time`, `description`, and `category` (nullable)
- Added typed properties to `prices` array items in v2 product schema: `product_id`, `price`, `currency`, `cost`, `direct_cost` (nullable), `notes`
- Fixed `BaseProduct.id`, `ProductVariation.id`, and product image `product_id` typed as `number` instead of `integer`
- Documented the `updated_since` query parameter for `GET /api/v2/products` which was supported by the API but absent from the spec
- Fixed `quantity` field type from `integer` to `number` in deal product response schema (`GET /api/v2/deals/{id}/products`) — the API supports decimal values such as `5.5`

## [33.4.0] - 2026-05-29
### Added
- Added `health_status` field to v1 project response schema (`GET /v1/projects`, `GET /v1/projects/{id}`)
- Added `health_status` as a writable field to v2 project request body (`POST /api/v2/projects`, `PATCH /api/v2/projects/{id}`)
### Fixed
- Fixed `health_status` field type from `string` to `integer` in v2 project response schema (`GET /api/v2/projects`, `GET /api/v2/projects/{id}`)

## [33.3.0] - 2026-05-29
### Added
- Added `project_id` parameter to `POST /v1/files` endpoint
- Added `project_id` & `project_name` properties to responses in `/v1/files/*` endpoints

## [33.2.0] - 2026-05-29
### Added
- Added `website`, `linkedin`, `industry`, `annual_revenue`, and `employee_count` fields to v2 organization response schema (`GET /api/v2/organizations`, `GET /api/v2/organizations/{id}`) — all nullable, not included by default
- Added `deal_id`, `person_id`, and `org_id` as optional query filter parameters to `GET /api/v2/projects`
### Fixed
- Fixed `BillingStartDate` format from non-standard `'YYYY-MM-DD'` to correct OAS3 `date` format in both v1 and v2 deal product schemas

## [33.1.1] - 2026-05-28

### Security
- Synced `package-lock.json` to match `package.json` `axios` specifier (`^1.16.0`), fixing stale lockfile metadata that referenced `^1.13.6`
- Removed redundant `flatted` override — parent `flat-cache@3.0.4` (`^3.1.0`) already resolves to `3.4.2`

## [33.1.0] - 2026-05-22

## [33.0.1] - 2026-05-13

### Fixed
- Updated `lodash` dependency from 4.17.21 to 4.18.1
- Updated `axios` dependency from 1.13.6 to 1.16.0
- Updated transitive dependencies via `npm audit fix`: `ajv`, `brace-expansion`, `diff`, `follow-redirects`, `js-yaml`, `minimatch`, `picomatch`, `yaml`

## [33.0.0] - 2026-05-05
### Added
- Added projects v2 API
- Added project boards v2 API
- Added project phases v2 API
- Added project tasks v2 API
- Added project search v2 API
- Added project templates v2 API
- Added project fields v2 API
- Added `include_option_labels` parameter for v2 GET deal, person and organization endpoints
- Added `include_labels` parameter to v2 GET deal, person, and organization endpoints

## [32.2.1] - 2026-04-20
### Changed
- Updated `flatted` dependency to version 3.4.2

## [32.2.0] - 2026-04-14
### Added
- Added `include_field_code` query parameter to Filters endpoints:
  - `GET /v1/filters/{id}`
  - `PUT /v1/filters/{id}`
  - `POST /v1/filters`
  - When set to `true`, each condition in the response includes a `field_code` field identifying the field by its code name. The value is `null` if the field code cannot be resolved.

## [32.1.0] - 2026-03-26
### Added
- Added `assignee_ids` field to Tasks endpoints:
  - `GET /v1/tasks`
  - `GET /v1/tasks/{id}`
  - `POST /v1/tasks`
  - `PUT /v1/tasks/{id}`

### Changed
- Updated dependencies

## [32.0.0] - 2026-03-13
### Removed
- Removed deprecated v1 endpoints that have v2 equivalents. See the [deprecation announcement](https://developers.pipedrive.com/changelog/post/deprecation-of-selected-api-v1-endpoints) for details. Migrate by switching imports from `versions/v1` to `versions/v2` and using the corresponding SDK methods listed below.

  **ActivitiesApi** (`import { ActivitiesApi } from 'pipedrive/versions/v2'`):
  - `v1.ActivitiesApi.getActivities()` → `v2.ActivitiesApi.getActivities()` (`GET /v1/activities` → `GET /api/v2/activities`)
  - `v1.ActivitiesApi.getActivitiesCollection()` → `v2.ActivitiesApi.getActivities()` (`GET /v1/activities/collection` → `GET /api/v2/activities`)
  - `v1.ActivitiesApi.getActivity()` → `v2.ActivitiesApi.getActivity()` (`GET /v1/activities/{id}` → `GET /api/v2/activities/{id}`)
  - `v1.ActivitiesApi.addActivity()` → `v2.ActivitiesApi.addActivity()` (`POST /v1/activities` → `POST /api/v2/activities`)
  - `v1.ActivitiesApi.updateActivity()` → `v2.ActivitiesApi.updateActivity()` (`PUT /v1/activities/{id}` → `PATCH /api/v2/activities/{id}`)
  - `v1.ActivitiesApi.deleteActivity()` → `v2.ActivitiesApi.deleteActivity()` (`DELETE /v1/activities/{id}` → `DELETE /api/v2/activities/{id}`)

  **DealsApi** (`import { DealsApi } from 'pipedrive/versions/v2'`):
  - `v1.DealsApi.getDeals()` → `v2.DealsApi.getDeals()` (`GET /v1/deals` → `GET /api/v2/deals`)
  - `v1.DealsApi.getDealsCollection()` → `v2.DealsApi.getDeals()` (`GET /v1/deals/collection` → `GET /api/v2/deals`)
  - `v1.DealsApi.getDeal()` → `v2.DealsApi.getDeal()` (`GET /v1/deals/{id}` → `GET /api/v2/deals/{id}`)
  - `v1.DealsApi.searchDeals()` → `v2.DealsApi.searchDeals()` (`GET /v1/deals/search` → `GET /api/v2/deals/search`)
  - `v1.DealsApi.addDeal()` → `v2.DealsApi.addDeal()` (`POST /v1/deals` → `POST /api/v2/deals`)
  - `v1.DealsApi.updateDeal()` → `v2.DealsApi.updateDeal()` (`PUT /v1/deals/{id}` → `PATCH /api/v2/deals/{id}`)
  - `v1.DealsApi.deleteDeal()` → `v2.DealsApi.deleteDeal()` (`DELETE /v1/deals/{id}` → `DELETE /api/v2/deals/{id}`)
  - `v1.DealsApi.getDealActivities()` → `v2.ActivitiesApi.getActivities({ deal_id })` (`GET /v1/deals/{id}/activities` → `GET /api/v2/activities?deal_id={id}`)
  - `v1.DealsApi.getDealPersons()` → `v2.PersonsApi.getPersons({ deal_id })` (`GET /v1/deals/{id}/persons` → `GET /api/v2/persons?deal_id={id}`)
  - `v1.DealsApi.getDealProducts()` → `v2.DealsApi.getDealProducts()` (`GET /v1/deals/{id}/products` → `GET /api/v2/deals/{id}/products`)
  - `v1.DealsApi.addDealProduct()` → `v2.DealsApi.addDealProduct()` (`POST /v1/deals/{id}/products` → `POST /api/v2/deals/{id}/products`)
  - `v1.DealsApi.updateDealProduct()` → `v2.DealsApi.updateDealProduct()` (`PUT /v1/deals/{id}/products/{product_attachment_id}` → `PATCH /api/v2/deals/{id}/products/{product_attachment_id}`)
  - `v1.DealsApi.deleteDealProduct()` → `v2.DealsApi.deleteDealProduct()` (`DELETE /v1/deals/{id}/products/{product_attachment_id}` → `DELETE /api/v2/deals/{id}/products/{product_attachment_id}`)

  **ItemSearchApi** (`import { ItemSearchApi } from 'pipedrive/versions/v2'`):
  - `v1.ItemSearchApi.searchItem()` → `v2.ItemSearchApi.searchItem()` (`GET /v1/itemSearch` → `GET /api/v2/itemSearch`)
  - `v1.ItemSearchApi.searchItemByField()` → `v2.ItemSearchApi.searchItemByField()` (`GET /v1/itemSearch/field` → `GET /api/v2/itemSearch/field`)

  **OrganizationsApi** (`import { OrganizationsApi } from 'pipedrive/versions/v2'`):
  - `v1.OrganizationsApi.getOrganizations()` → `v2.OrganizationsApi.getOrganizations()` (`GET /v1/organizations` → `GET /api/v2/organizations`)
  - `v1.OrganizationsApi.getOrganizationsCollection()` → `v2.OrganizationsApi.getOrganizations()` (`GET /v1/organizations/collection` → `GET /api/v2/organizations`)
  - `v1.OrganizationsApi.getOrganization()` → `v2.OrganizationsApi.getOrganization()` (`GET /v1/organizations/{id}` → `GET /api/v2/organizations/{id}`)
  - `v1.OrganizationsApi.searchOrganization()` → `v2.OrganizationsApi.searchOrganization()` (`GET /v1/organizations/search` → `GET /api/v2/organizations/search`)
  - `v1.OrganizationsApi.addOrganization()` → `v2.OrganizationsApi.addOrganization()` (`POST /v1/organizations` → `POST /api/v2/organizations`)
  - `v1.OrganizationsApi.updateOrganization()` → `v2.OrganizationsApi.updateOrganization()` (`PUT /v1/organizations/{id}` → `PATCH /api/v2/organizations/{id}`)
  - `v1.OrganizationsApi.deleteOrganization()` → `v2.OrganizationsApi.deleteOrganization()` (`DELETE /v1/organizations/{id}` → `DELETE /api/v2/organizations/{id}`)
  - `v1.OrganizationsApi.getOrganizationDeals()` → `v2.DealsApi.getDeals({ org_id })` (`GET /v1/organizations/{id}/deals` → `GET /api/v2/deals?org_id={id}`)
  - `v1.OrganizationsApi.getOrganizationActivities()` → `v2.ActivitiesApi.getActivities({ org_id })` (`GET /v1/organizations/{id}/activities` → `GET /api/v2/activities?org_id={id}`)
  - `v1.OrganizationsApi.getOrganizationPersons()` → `v2.PersonsApi.getPersons({ org_id })` (`GET /v1/organizations/{id}/persons` → `GET /api/v2/persons?org_id={id}`)

  **PersonsApi** (`import { PersonsApi } from 'pipedrive/versions/v2'`):
  - `v1.PersonsApi.getPersons()` → `v2.PersonsApi.getPersons()` (`GET /v1/persons` → `GET /api/v2/persons`)
  - `v1.PersonsApi.getPersonsCollection()` → `v2.PersonsApi.getPersons()` (`GET /v1/persons/collection` → `GET /api/v2/persons`)
  - `v1.PersonsApi.getPerson()` → `v2.PersonsApi.getPerson()` (`GET /v1/persons/{id}` → `GET /api/v2/persons/{id}`)
  - `v1.PersonsApi.searchPersons()` → `v2.PersonsApi.searchPersons()` (`GET /v1/persons/search` → `GET /api/v2/persons/search`)
  - `v1.PersonsApi.addPerson()` → `v2.PersonsApi.addPerson()` (`POST /v1/persons` → `POST /api/v2/persons`)
  - `v1.PersonsApi.updatePerson()` → `v2.PersonsApi.updatePerson()` (`PUT /v1/persons/{id}` → `PATCH /api/v2/persons/{id}`)
  - `v1.PersonsApi.deletePerson()` → `v2.PersonsApi.deletePerson()` (`DELETE /v1/persons/{id}` → `DELETE /api/v2/persons/{id}`)
  - `v1.PersonsApi.getPersonDeals()` → `v2.DealsApi.getDeals({ person_id })` (`GET /v1/persons/{id}/deals` → `GET /api/v2/deals?person_id={id}`)
  - `v1.PersonsApi.getPersonActivities()` → `v2.ActivitiesApi.getActivities({ person_id })` (`GET /v1/persons/{id}/activities` → `GET /api/v2/activities?person_id={id}`)

  **PipelinesApi** (`import { PipelinesApi } from 'pipedrive/versions/v2'`):
  - `v1.PipelinesApi.getPipelines()` → `v2.PipelinesApi.getPipelines()` (`GET /v1/pipelines` → `GET /api/v2/pipelines`)
  - `v1.PipelinesApi.getPipeline()` → `v2.PipelinesApi.getPipeline()` (`GET /v1/pipelines/{id}` → `GET /api/v2/pipelines/{id}`)
  - `v1.PipelinesApi.addPipeline()` → `v2.PipelinesApi.addPipeline()` (`POST /v1/pipelines` → `POST /api/v2/pipelines`)
  - `v1.PipelinesApi.updatePipeline()` → `v2.PipelinesApi.updatePipeline()` (`PUT /v1/pipelines/{id}` → `PATCH /api/v2/pipelines/{id}`)
  - `v1.PipelinesApi.deletePipeline()` → `v2.PipelinesApi.deletePipeline()` (`DELETE /v1/pipelines/{id}` → `DELETE /api/v2/pipelines/{id}`)

  **ProductsApi** (`import { ProductsApi } from 'pipedrive/versions/v2'`):
  - `v1.ProductsApi.getProducts()` → `v2.ProductsApi.getProducts()` (`GET /v1/products` → `GET /api/v2/products`)
  - `v1.ProductsApi.getProduct()` → `v2.ProductsApi.getProduct()` (`GET /v1/products/{id}` → `GET /api/v2/products/{id}`)
  - `v1.ProductsApi.searchProducts()` → `v2.ProductsApi.searchProducts()` (`GET /v1/products/search` → `GET /api/v2/products/search`)
  - `v1.ProductsApi.addProduct()` → `v2.ProductsApi.addProduct()` (`POST /v1/products` → `POST /api/v2/products`)
  - `v1.ProductsApi.updateProduct()` → `v2.ProductsApi.updateProduct()` (`PUT /v1/products/{id}` → `PATCH /api/v2/products/{id}`)
  - `v1.ProductsApi.deleteProduct()` → `v2.ProductsApi.deleteProduct()` (`DELETE /v1/products/{id}` → `DELETE /api/v2/products/{id}`)

  **StagesApi** (`import { StagesApi } from 'pipedrive/versions/v2'`):
  - `v1.StagesApi.getStages()` → `v2.StagesApi.getStages()` (`GET /v1/stages` → `GET /api/v2/stages`)
  - `v1.StagesApi.getStage()` → `v2.StagesApi.getStage()` (`GET /v1/stages/{id}` → `GET /api/v2/stages/{id}`)
  - `v1.StagesApi.addStage()` → `v2.StagesApi.addStage()` (`POST /v1/stages` → `POST /api/v2/stages`)
  - `v1.StagesApi.updateStage()` → `v2.StagesApi.updateStage()` (`PUT /v1/stages/{id}` → `PATCH /api/v2/stages/{id}`)
  - `v1.StagesApi.deleteStage()` → `v2.StagesApi.deleteStage()` (`DELETE /v1/stages/{id}` → `DELETE /api/v2/stages/{id}`)
### Fixed
- Made `picture_id`, `org_id`, `label`, `last_name`, `cc_email`, `last_incoming_mail_time`, and `last_outgoing_mail_time` nullable in person and organization schemas to match real API behavior

## [31.6.0] - 2026-03-05
### Changed
- Changed `board_id` and `phase_id` to be optional in `POST /api/v1/projects`

## [31.5.0] - 2026-03-04
### Added
- Added `source_deal_id` field to Lead schema to track the deal ID when a lead is converted from a deal
- Added `source_lead_id` field to v2 Deal schema to track the lead ID when a deal is converted from a lead

## [31.4.0] - 2026-02-16
### Fixed
- Fixed `GET /v1/deals/{id}/participants` and `POST /v1/deals/{id}/participants` response schemas to accurately represent the API response structure. Added `DealParticipantItem` schema with proper nesting of `email` and `phone` fields within `person_id` object, replacing incorrect `PersonItem` reference.

## [31.3.0] - 2026-02-06
### Added
- Added `custom_fields` property to the Person entity request schema in v2 endpoints that will fix types in endpoints:
	- `POST /api/v2/persons`
	- `PATCH /api/v2/persons/{id}`
- Added `custom_fields` property to the Product entity request schema in v2 endpoints that will fix types in endpoints:
	- `POST /api/v2/products`
	- `PATCH /api/v2/products/{id}`

## [31.2.1] - 2026-01-30
### Fixed
- Fixed incorrect type definitions for `label` fields in v2 Persons API request schema (`PersonRequestBody`). The `label` field for both `phones` and `emails` arrays was incorrectly typed as `boolean` instead of `string`, causing SDK type generation issues. Labels now correctly accept string values like 'work', 'home', 'mobile', and 'other'.

## [31.2.0] - 2026-01-30
### Changed
- Removed beta labels from v2 lead/deal conversion endpoints:
  - `GET /api/v2/leads/{id}/convert/status/{conversion_id}`
  - `POST /api/v2/leads/{id}/convert`
  - `GET /api/v2/deals/{id}/convert/status/{conversion_id}`
  - `POST /api/v2/deals/{id}/convert`
- Removed beta labels from v2 deal installments endpoints:
  - `GET /api/v2/deals/installments`
  - `POST /api/v2/deals/{id}/installments`
  - `PATCH /api/v2/deals/{id}/installments/{installment_id}`
  - `DELETE /api/v2/deals/{id}/installments/{installment_id}`
- Removed beta labels from v2 product images endpoints:
  - `GET /api/v2/products/{id}/images`
  - `POST /api/v2/products/{id}/images`
  - `PUT /api/v2/products/{id}/images`
  - `DELETE /api/v2/products/{id}/images`

## [31.1.0] - 2026-01-30
### Added
- Added `updated_since` query parameter to `GET /v1/leads` endpoint to filter leads by their `update_time`
- Added `updated_since` query parameter to `GET /v1/notes` endpoint to filter notes by their `update_time`

## [31.0.0] - 2026-01-27
### Removed
- Removed deprecated bulk delete endpoints:
  - `DELETE /v1/activities`
  - `DELETE /v1/activityTypes`
  - `DELETE /v1/deals`
  - `DELETE /v1/organizations`
  - `DELETE /v1/persons`
  - `DELETE /v1/stages`
Please use the single delete endpoints instead, for example `DELETE /api/v2/activities/{id}`.

## [30.11.0] - 2026-01-27
### Added
- Added `smart_bcc_email` to optional `include_fields` in Persons and Organizations API v2

## [30.10.0] - 2026-01-27
### Added
- Added `smart_bcc_email` to optional `include_fields` in Persons and Organizations API v2

## [30.9.1] - 2026-01-27
### Added
- Added `GET /api/v2/persons/{id}/picture` endpoint to retrieve picture information for a specific person, including ID, file size, and URLs for both 128x128 (thumbnail) and 512x512 (full-size) versions of the person's profile picture

## [30.9.0] - 2026-01-27
### Added
- Added `GET /api/v2/persons/{id}/picture` endpoint to retrieve picture information for a specific person, including ID, file size, and URLs for both 128x128 (thumbnail) and 512x512 (full-size) versions of the person's profile picture

## [30.8.1] - 2026-01-27
### Fixed
- Removed `is_selected` from `/api/v2/pipelines` response, the field was never returned

## [30.8.0] - 2025-12-05
### Added
- Added three new OAuth2 scopes for field management:
  - `deal-fields:full` - Allows applications to create, read, update and delete deal fields
  - `product-fields:full` - Allows applications to create, read, update and delete product fields
  - `contact-fields:full` - Allows applications to create, read, update and delete person and organization fields

## [30.7.0] - 2025-12-03
### Added
- Documented the following new v2 endpoints:
  - `GET /api/v2/activityFields`
  - `GET /api/v2/dealFields`
  - `GET /api/v2/organizationFields`
  - `GET /api/v2/personFields`
  - `GET /api/v2/productFields`
  - `GET /api/v2/activityFields/{field_code}`
  - `GET /api/v2/dealFields/{field_code}`
  - `GET /api/v2/organizationFields/{field_code}`
  - `GET /api/v2/personFields/{field_code}`
  - `GET /api/v2/productFields/{field_code}`
  - `POST /api/v2/dealFields`
  - `POST /api/v2/organizationFields`
  - `POST /api/v2/personFields`
  - `POST /api/v2/productFields`
  - `DELETE /api/v2/dealFields/{field_code}`
  - `DELETE /api/v2/organizationFields/{field_code}`
  - `DELETE /api/v2/personFields/{field_code}`
  - `DELETE /api/v2/productFields/{field_code}`
  - `POST /api/v2/dealFields/{field_code}/options`
  - `POST /api/v2/organizationFields/{field_code}/options`
  - `POST /api/v2/personFields/{field_code}/options`
  - `POST /api/v2/productFields/{field_code}/options`
  - `PATCH /api/v2/dealFields/{field_code}/options`
  - `PATCH /api/v2/organizationFields/{field_code}/options`
  - `PATCH /api/v2/personFields/{field_code}/options`
  - `PATCH /api/v2/productFields/{field_code}/options`
  - `DELETE /api/v2/dealFields/{field_code}/options`
  - `DELETE /api/v2/organizationFields/{field_code}/options`
  - `DELETE /api/v2/personFields/{field_code}/options`
  - `DELETE /api/v2/productFields/{field_code}/options`

## [30.6.0] - 2025-12-03
### Added
- Added `GET /v1/leadFields` endpoint for fetching all lead fields

## [30.5.0] - 2025-12-02
### Added
- Added `deal_id` query parameter to the GET `/v2/persons` endpoint

## [30.4.0] - 2025-11-18
### Added
- Added `POST /products/{id}/duplicate` endpoint for duplicating an existing product

## [30.3.3] - 2025-11-18
### Fixed
- Prepared `nullable: true` to fields that can return null values in schemas for Field and Roles schemas

## [30.3.2] - 2025-11-03
### Fixed
- Fixed return type for `filesApi.downloadFile` function

## [30.3.1] - 2025-11-03
### Fixed
- Corrected `FieldResponse` schema to use `GetField` instead of `Field` to ensure GET responses accurately reflect all field types returned by the API

## [30.3.0] - 2025-10-06
## Added
- Added `is_archived` field in search response schemas for deals and leads

## [30.2.1] - 2025-10-06
### Fixed
-   Fixed PHP SDK v2 Configuration to use correct `/v2` API endpoints after OAuth token refresh instead of defaulting to `/v1`

## [30.2.0] - 2025-10-06
### Added
-   Added `POST /deals/{id}/products/bulk` endpoint for creating multiple deal products at once (max 100 per request)
-   Added `DELETE /deals/{id}/products` endpoint for deleting multiple deal products at once (max 100 per request)

## [30.1.0] - 2025-10-06
### Added
-   Added `POST /deals/{id}/products/bulk` endpoint for creating multiple deal products at once (max 100 per request)
-   Added `DELETE /deals/{id}/products` endpoint for deleting multiple deal products at once (max 100 per request)

## [30.0.0] - 2025-10-06
### Changed
- Removed deprecated `person_name`, `organization_name`, and `email` lead fields from itemSearch endpoints

## [29.2.5] - 2025-10-03

## [29.2.4] - 2025-09-26
### Fixed
- Fixed incorrect description for max `limit` parameter in itemSearch v2 endpoint

## [29.2.3] - 2025-09-16
### Fixed
- Fixed incorrect `custom_fields` schema implementations by using the proper shared definition from `custom-fields.yaml`

## [29.2.2] - 2025-09-08
### Fixed
- Fixed incorrect `custom_fields` schema implementations by using the proper shared definition from `custom-fields.yaml`

## [29.2.1] - 2025-09-03
### Added
- Documented the `custom_fields` in /v2 api for create organization and update deal
### Added
- Documented the `name` property in the Webhooks API for the following endpoints:
  - `GET /v1/webhooks`
  - `POST /v1/webhooks`

## [29.2.0] - 2025-09-03
### Added
- Documented the `name` property in the Webhooks API for the following endpoints:
  - `GET /v1/webhooks`
  - `POST /v1/webhooks`

## [29.1.0] - 2025-09-03
### Added
- Add documentation for product images functionality:
  - `GET` `/api/v2/products/{id}/images` endpoint
  - `POST` `/api/v2/products/{id}/images` endpoint
  - `PUT` `/api/v2/products/{id}/images` endpoint
  - `DELETE` `/api/v2/products/{id}/images` endpoint

## [29.0.0] - 2025-09-03
### Removed
- Removed all endpoints of the Subscriptions feature
  - GET /v1/subscriptions/{id}
  - GET /v1/subscriptions/find/{dealId}
  - GET /v1/subscriptions/{id}/payments
  - POST /v1/subscriptions/recurring
  - POST /v1/subscriptions/installment
  - PUT /v1/subscriptions/recurring/{id}
  - PUT /v1/subscriptions/installment/{id}
  - PUT /v1/subscriptions/recurring/{id}/cancel
  - DELETE /v1/subscriptions/{id}

## [28.0.2] - 2025-07-07
### Added
- Added `custom_fields` type to `deal`, `person`, `organization`, `product` schemas

## [28.0.1] - 2025-06-25
### Fixed
- Removed not supported `add_time`, `update_time` and `stage_change_time` from `PATCH /v2/deals/:id` request body

## [28.0.0] - 2025-06-16
### Removed
- Removed `deals_summary` from `GET /v1/stages/:id` and `GET /v1/pipelines/:id`
- Removed `totals_convert_currency` query parameter from `GET /v1/pipelines/:id`
- Removed `everyone` query parameter from `GET /v1/stages/:id`

## [27.2.1] - 2025-06-09
### Added
- Documented `address` property in the Organization v2 API for add and update endpoints:
  - `POST /v2/organizations`
  - `PATCH /v2/organizations/{id}`

## [27.2.0] - 2025-06-02
### Changed
- Bump `axios` from `1.3.3` to `1.9.0`
- Update README with an example of fetching deal details

## [27.1.1] - 2025-05-23
### Fixed
- Fixed the OAuth scopes of Deal to Lead conversion and Lead to Deal conversion endpoints

## [27.1.0] - 2025-05-23
### Added
- Added `smart_bcc_email` to optional `include_fields` in Deals API v2

## [27.0.1] - 2025-05-23
### Added
- Added `is_archived` to request bodies of POST `deals` endpoints and PUT/PATCH `/deals/:id` endpoints
- Added `archive_time` to request bodies of POST `deals` endpoints

## [27.0.0] - 2025-05-09
### Changed
- Send token in the `x-api-token` header instead of `api_token` query parameter

## [26.0.0] - 2025-05-07
### Fixed
- Fixed the OAuth scope of "Add a follower to a product" endpoint in API v2
### Added
- Added `creator_user_id` to responses of Activities v2 endpoints
- Added `marketing_status` documentation to Persons v2 endpoints
- Added archived deals/leads endpoints:
  - `GET /v1/deals/archived`
  - `GET /v2/deals/archived`
  - `GET /v1/deals/timeline/archived`
  - `GET /v1/deals/summary/archived`
  - `GET /v1/leads/archived`
- Added `is_archived` and `archive_time` properties to deals endpoints response
- Added option to use `sort_by=due_date` sorting for `GET /api/v2/activities`
- Added option to use `done=true/false` quick filter for `GET /api/v2/activities`
- Added `project_id` and `pinned_to_project_flag` query parameter to the GET `/notes` endpoint
- Added `project_id` and `pinned_to_project_flag` request bodies to the POST/PUT `/notes` endpoint
- Added `project_id` and `pinned_to_project_flag` to success responses of GET/POST/PUT
### Changed
- Deprecated `GET /v1/activities` in favor of `GET /api/v2/activities`
- Deprecated `GET /v1/activities/collection` in favor of `GET /api/v2/activities`
- Deprecated `GET /v1/activities/{id}` in favor of `GET /api/v2/activities/{id}`
- Deprecated `POST /v1/activities` in favor of `POST /api/v2/activities`
- Deprecated `PUT /v1/activities/{id}` in favor of `PATCH /api/v2/activities/{id}`
- Deprecated `DELETE /v1/activities/{id}` in favor of `DELETE /api/v2/activities/{id}`
- Deprecated `DELETE /v1/activities` in favor of `DELETE /api/v2/activities/{id}`
- Deprecated `GET /v1/deals` in favor of `GET /api/v2/deals`
- Deprecated `GET /v1/deals/collection` in favor of `GET /api/v2/deals`
- Deprecated `GET /v1/deals/{id}` in favor of `GET /api/v2/deals/{id}`
- Deprecated `GET /v1/deals/search` in favor of `GET /api/v2/deals/search`
- Deprecated `POST /v1/deals` in favor of `POST /api/v2/deals`
- Deprecated `PUT /v1/deals/{id}` in favor of `PATCH /api/v2/deals`
- Deprecated `DELETE /v1/deals/{id}` in favor of `DELETE /api/v2/deals/{id}`
- Deprecated `DELETE /v1/deals` in favor of `DELETE /api/v2/deals/{id}`
- Deprecated `GET /v1/deals/{id}/activities` in favor of `GET /api/v2/activities?deal_id={id}`
- Deprecated `GET /v1/deals/{id}/persons` in favor of `GET /api/v2/persons?deal_id={id}`
- Deprecated `GET /v1/persons` in favor of `GET /api/v2/persons`
- Deprecated `GET /v1/persons/collection` in favor of `GET /api/v2/persons`
- Deprecated `GET /v1/persons/{id}` in favor of `GET /api/v2/persons/{id}`
- Deprecated `GET /v1/persons/search` in favor of `GET /api/v2/persons/search`
- Deprecated `POST /v1/persons` in favor of `POST /api/v2/persons`
- Deprecated `PUT /v1/persons/{id}` in favor of `PATCH /api/v2/persons/{id}`
- Deprecated `DELETE /v1/persons/{id}` in favor of `DELETE /api/v2/persons/{id}`
- Deprecated `DELETE /v1/persons` in favor of `DELETE /api/v2/persons/{id}`
- Deprecated `GET /v1/persons/{id}/deals` in favor of `GET /api/v2/deals?person_id={id}`
- Deprecated `GET /v1/persons/{id}/activities` in favor of `GET /api/v2/activities?person_id={id}`
- Deprecated `GET /v1/organizations` in favor of `GET /api/v2/organizations`
- Deprecated `GET /v1/organizations/collection` in favor of `GET /api/v2/organizations`
- Deprecated `GET /v1/organizations/{id}` in favor of `GET /api/v2/organizations/{id}`
- Deprecated `GET /v1/organizations/search` in favor of `GET /api/v2/organizations/search`
- Deprecated `POST /v1/organizations` in favor of `POST /api/v2/organizations`
- Deprecated `PUT /v1/organizations/{id}` in favor of `PATCH /api/v2/organizations/{id}`
- Deprecated `DELETE /v1/organizations/{id}` in favor of `DELETE /api/v2/organizations/{id}`
- Deprecated `DELETE /v1/organizations` in favor of `DELETE /api/v2/organizations/{id}`
- Deprecated `GET /v1/organizations/{id}/deals` in favor of `GET /api/v2/deals?org_id={id}`
- Deprecated `GET /v1/organizations/{id}/activities` in favor of `GET /api/v2/activities?org_id={id}`
- Deprecated `GET /v1/organizations/{id}/persons` in favor of `GET /api/v2/persons?org_id={id}`
- Deprecated `GET /v1/products` in favor of `GET /api/v2/products`
- Deprecated `GET /v1/products/{id}` in favor of `GET /api/v2/products/{id}`
- Deprecated `GET /v1/products/search` in favor of `GET /api/v2/products/search`
- Deprecated `POST /v1/products` in favor of `POST /api/v2/products`
- Deprecated `PUT /v1/products/{id}` in favor of `PATCH /api/v2/products/{id}`
- Deprecated `DELETE /v1/products/{id}` in favor of `DELETE /api/v2/products/{id}`
- Deprecated `GET /v1/pipelines` in favor of `GET /api/v2/pipelines`
- Deprecated `GET /v1/pipelines/{id}` in favor of `GET /api/v2/pipelines/{id}`
- Deprecated `POST /v1/pipelines` in favor of `POST /api/v2/pipelines`
- Deprecated `PUT /v1/pipelines/{id}` in favor of `PATCH /api/v2/pipelines/{id}`
- Deprecated `DELETE /v1/pipelines/{id}` in favor of `DELETE /api/v2/pipelines/{id}`
- Deprecated `GET /v1/stages` in favor of `GET /api/v2/stages`
- Deprecated `GET /v1/stages/{id}` in favor of `GET /api/v2/stages/{id}`
- Deprecated `POST /v1/stages` in favor of `POST /api/v2/stages`
- Deprecated `PUT /v1/stages/{id}` in favor of `PATCH /api/v2/stages/{id}`
- Deprecated `DELETE /v1/stages/{id}` in favor of `DELETE /api/v2/stages/{id}`
- Deprecated `DELETE /v1/stages` in favor of `DELETE /api/v2/stages/{id}`
- Deprecated `GET /v1/itemSearch` in favor of `GET /api/v2/itemSearch`
- Deprecated `GET /v1/itemSearch/field` in favor of `GET /api/v2/itemSearch/field`
- Updated non archived deals/leads endpoint description to specify that following endpoints do not return archived items:
  - `GET /v1/deals`
  - `GET /v2/deals`
  - `GET /v1/deals/timeline`
  - `GET /v1/deals/summary`
  - `GET /v1/leads`
- Removed deprecated `archived_status` query parameter from leads endpoints

## [25.0.0] - 2025-03-31
### Changed
- Updated `item_price` field data type in products from integer -> number for products and deal products
### Fixed
- Added missing `partnership` value for user access apps list

### Added
- Notice informing the users of the upcoming Subscriptions API deprecation:
  - `GET /v1/subscriptions/{id}`
  - `GET /v1/subscriptions/find/{dealId}`
  - `GET /v1/subscriptions/{id}/payments`
  - `POST /v1/subscriptions/recurring`
  - `POST /v1/subscriptions/installment`
  - `PUT /v1/subscriptions/recurring/{id}`
  - `PUT /v1/subscriptions/installment/{id}`
  - `PUT /v1/subscriptions/recurring/{id}/cancel`
  - `DELETE /v1/subscriptions/{id}`

### Changed
- Updated Webhooks endpoints to v2, including available event_action and event_object properties

## [24.2.0] - 2025-03-12
### Added
- Added `GET /v2/deals/installments` endpoint to fetch all installments added to a list of deals with cursor pagination
- Added `POST /v2/deals/{id}/installments` endpoint to add an installment to a deal
- Added `PATCH /v2/deals/{id}/installments/{installment_id}` endpoint to edit an installment
- Added `DELETE /v2/deals/{id}/installments/{installment_id}` endpoint to delete an installment
- Added AdditionalData to v2 modals

## [24.1.1] - 2025-02-11
### Fixed
- Updated supported enum values for webhook types in the `GET /webhooks` endpoint

## [24.1.0] - 2025-02-06
### Added

- Added “pipeline_id” query parameter to GET /api/v1/deals/summary endpoint

### Changed

- Updated list of lead label colors to include 'brown', 'dark-gray', 'orange', 'pink'

## [24.0.0] - 2025-01-30
### Added

- Introduced a new client-nodejs library with full TypeScript support
- Added compatibility for both API v1 and v2 endpoints. See migration guide for more details
- Add documentation for installments functionality:
  - `POST` `/v1/deals/{id}/products` endpoint
  - `PUT` `/v1/deals/{id}/products/{product_attachment_id}` endpoint
  - `DELETE` `/v1/deals/{id}/products/{product_attachment_id}` endpoint
  - `POST` `/v2/deals/{id}/products` endpoint
  - `PATCH` `/v2/deals/{id}/products/{product_attachment_id}` endpoint
  - `DELETE` `/v2/deals/{id}/products/{product_attachment_id}` endpoint
- Added the field “notes” to product prices in the body and response for v1 and v2
- Added the field “overhead_cost” to the product variation prices in the response for v1
- Added the field “direct_cost” to the product variation prices in the response and body for v2
- Add “custom_fields” query paremeter to GET /api/v2/products

### Changed

- Reduce maximum `limit` query param to 100 for the following endpoints
  - GET v1/files
  - GET v1/deals/{id}/files
  - GET v1/organizations/{id}/files
  - GET v1/persons/{id}/files
  - GET /v1/products/{id}/files

## [23.4.3] - 2024-11-22
### Added
- Add "additionalProperties" to entities with custom fields
### Changed
- Updated the code examples in the README for the JavaScript SDK
### Added
- Add "custom_fields" query paremeter to GET /api/v2/products

## [23.4.2] - 2024-10-31
### Changed
- Updated the code examples in the README for the JavaScript SDK
### Added
- Add "custom_fields" query paremeter to GET /api/v2/products

## [23.4.1] - 2024-10-09

### Changed
- Migrate publish flow from Jenkins to GitHub Actions
- Add devops-tooling as owner for .github/workflows/cicd_*

## [23.4.0] - 2024-09-24
### Changed
- Added the field "notes" to product prices in the body and response for v1 and v2
- Added the field "overhead_cost" to the product variation prices in the response for v1
- Added the field "direct_cost" to the product variation prices in the response and body for v2

## [23.3.0] - 2024-09-23
### Added
- Add documentation for installments functionality:
  - `POST` `/v1/deals/{id}/products` endpoint
  - `PUT` `/v1/deals/{id}/products/{product_attachment_id}` endpoint
  - `DELETE` `/v1/deals/{id}/products/{product_attachment_id}` endpoint
  - `POST` `/v2/deals/{id}/products` endpoint
  - `PATCH` `/v2/deals/{id}/products/{product_attachment_id}` endpoint
  - `DELETE` `/v2/deals/{id}/products/{product_attachment_id}` endpoint

## [23.2.6] - 2024-09-06
### Fixed
- Deleted unused file with long name

## [23.2.5] - 2024-08-27
### Fixed
- Updated default values for "billing_frequency_cycles", "billing_start_date" fields

## [23.2.4] - 2024-08-13
### Fixed
- Added "filter_id" to GET /api/v2/deals documentation

## [23.2.3] - 2024-08-12
### Fixed
- Fix "label_ids" field formatting.

## [23.2.2] - 2024-08-07
### Fixed
- Added the missing "label_ids" field to the contacts endpoints.

## [23.2.1] - 2024-08-01
### Fixed
- Added missing "description" parameter to "Add a product" and "Update a product" endpoints

## [23.2.0] - 2024-07-25
### Added
- Notice informing the users of the upcoming Activity Invites feature deprecation:
  - `POST` and `PUT` `/v1/activities` endpoints

## [23.1.0] - 2024-07-03
### Added
- Added `notes` field to Prices in:
  - `GET` and `POST` `/v2/products/{productId}/variations` endpoints
  - `PATCH` `/api/v2/products/{productId}/variations/{productVariationId}` endpoint

## [23.0.0] - 2024-06-14
### Removed
- Removed request and response fields `duration` and `duration_unit` for all endpoints of deals and products using them

## [22.10.1] - 2024-06-07
### Removed
- Cleanup unused company settings

## [22.10.0] - 2024-06-07
### Added
Added `acv`, `mrr`, `arr`, `acv_currency`, `mrr_currency`, and `arr_currency` to the BaseDeal entity and the following endpoints' response:
- `GET`, `POST` `/v1/deals`
- `GET`, `PUT` `/v1/deals/{id}`
- `GET` `/v1/deals/timeline`
- `PUT` `/v1/deals/{id}/merge`
- `POST` `/v1/deals/{id}/duplicate`

## [22.9.0] - 2024-05-30
### Fixed
- Documentation for response models: changed property names to snake_case instead of camelCase

## [22.8.2] - 2024-05-29
### Fixed
- Fixed documentation: property `value` of Lead is nullable.

## [22.8.1] - 2024-05-29
### Removed
- Removed mention of address autocompletion by Google in Add Activites endpoint and other entities(organization, person, deal) fields.

## [22.8.0] - 2024-05-21
### Added
- Added `origin`, `origin_id`, `channel` and `channel_id` parameters representing the Source for Lead and Deal entity.

## [22.7.0] - 2024-05-14
### Added
- Added `billing_frequency`, `billing_frequency_cycles` and `billing_start_date` fields to
  - `GET`, `POST` and `PUT` `/v1/deals/{id}/products` endpoints
  - `GET`, `POST` and `PATCH` `/v2/deals/{id}/products` endpoints
  - `GET` `/v2/deals/products` endpoint
- Added `billing_frequency`, `billing_frequency_cycles` fields to
  - `GET`, `POST` and `PUT` `/v1/products` endpoints
  - `GET` `/v1/products/{id}` endpoint
  - `GET`, `POST` and `PATCH` `/v2/products` endpoints
  - `GET` `/v2/products/{id}` endpoints

## [22.6.1] - 2024-04-18
### Added
- Added `is_deleted` parameter for `/v1/users/*` responses.

## [22.6.0] - 2024-04-05
### Added
- Added documentation for new endpoints `/deals/{id}/changelog`, `/persons/{id}/changelog` and `/organizations/{id}/changelog`.

## [22.5.0] - 2024-02-02
### Added
- Added documentation for new endpoint `/deals/{id}/participantsChangelog`.

## [22.4.0] - 2024-01-05
### Added
- Added documentation for `/meetings/userProviderLinks` endpoints

## [22.3.0] - 2023-10-17
- Add `Projects`, `ProjectTemplates` and `Tasks` public routes.

## [22.2.0] - 2023-10-11
### Changed
- Changed node version in .nvmrc and fixed vulnerable dependencies

## [22.1.0] - 2023-10-11
### Fixed
- Incorrect type of `options`  for the `POST and PUT /dealFields, /personFields and /organizationFields` endpoints

### Added
- Documented `label` parameter for the deal, person, org entities.

## [22.0.2] - 2023-09-12
### Fixed
- Fixed incorrect response schema for the `GET /deals/{id}/products` endpoint

## [22.0.1] - 2023-09-12
### Changed
- Added further details on behavior of `end_date` for `PUT /v1/subscriptions/recurring/{id}/cancel`

## [22.0.0] - 2023-08-30
### Removed
- Removed request and response fields `sum_no_discount` for `GET /deals/{id}/products`, `POST /deals/{id}/products` and `PUT /deals/{id}/products/{product_attachment_id}`

## [21.2.0] - 2023-08-22
### Fixed
- Fixed incorrect parameter descriptions for the `PUT /deals/{id}` endpoint

## [21.1.0] - 2023-07-28
### Added
- Added `GET /organizations/collection` endpoint to fetch all organizations with cursor pagination
- Added `GET /persons/collection` endpoint to fetch all persons with cursor pagination

## [21.0.0] - 2023-07-27
### Fixed
- Variable name in the "Complete example" paragraph in the README

## [20.5.2] - 2023-07-19
### Fixed
- Variable name in the "Complete example" paragraph in the README

## [20.5.1] - 2023-07-18
### Changed
- Added list of searchable custom field types to persons, organizations, products and deals search endpoints descriptions.

## [20.5.0] - 2023-07-17
### Added
- `deprecated_operators` field to `GET /filters/helpers` endpoint response

## [20.4.0] - 2023-07-13
### Changed
- Changed `product_id` body parameter to be optional for Update Deal Product endpoint

## [20.3.0] - 2023-06-13
### Changed
- Schemas for `call-logs` as they only included `base-response` without additional properties in the response schema

## [20.2.0] - 2023-06-13
### Changed
- Schemas for `call-logs` as they only included `base-response` without additional properties in the response schema

## [20.1.1] - 2023-06-05
### Removed
- `enum` keyword from boolean schema attributes as its possible values are not the string type

## [20.1.0] - 2023-06-05
### Changed
- Update the paths to DealStrict and DealNonStrict schemas

## [20.0.2] - 2023-05-23

## [20.0.1] - 2023-05-23
### Changed
- Updated README.md file: fixed documentation links, added content table

## [20.0.0] - 2023-05-22
### Removed

Based on this [Changelog post](https://developers.pipedrive.com/changelog/post/removal-of-codevariations_enabledcode-response-field-from-codeget-dealsidproductscode):

- Removed `variations_enabled` response field from `GET /deals/{id}/products`

## [19.1.0] - 2023-04-27
### Added
- Added `revokeToken` function to the sdk. With this function you can revoke an access token or refresh token (mark an app as uninstalled).

## [19.0.1] - 2023-04-27
### Changed
- Updated `label` field data type in response examples from number -> string for Deals related endpoints
- Changed `active_flag`, `enabled_flag`, and `selectable` body parameters and response examples data type from number -> boolean for all Products related endpoints

## [19.0.0] - 2023-04-04
### Removed
Based on this [Changelog post](https://developers.pipedrive.com/changelog/post/breaking-changes-in-4-products-related-endpoints):
- Removed non product-related fields from the response of `GET /products/{id}/files`
- Removed `product_attachment_id` response field from `POST /deals/{id}/products` and `DELETE /deals/{id}/products/{product_attachment_id}`
- Removed mistakenly documented pagination fields from `GET /products/{id}/permittedUsers`
- Removed `item_price` and `quantity` as required request fields from `PUT /deals/{id}/products/{product_attachment_id}`
### Changed
Based on this [Changelog post](https://developers.pipedrive.com/changelog/post/breaking-changes-in-4-products-related-endpoints):
- Updated the `sort` query parameter for `GET /products/{id}/files` to only support `id` and `update_time` field keys
- For `PUT /deals/{id}/products/{product_attachment_id}`: parameters `item_price` and `quantity` are not required
- Changed `active_flag`, `enabled_flag`, and `selectable` body parameters and response examples data type from number -> boolean for all Products related endpoints
### Added
- Added an optional `duration_unit` body parameter for `PUT /deals/{id}/products/{product_attachment_id}` and `POST /deals/{id}/products`
- Added `GET /leads/:id/permittedUsers` endpoint to retrieve the users that have access to a certain lead
- Added the `version` body parameter to `POST /webhooks` endpoint
- Added pagination parameters documentation for `GET /stages` endpoint
- Added `GET /roles/:id/pipelines` endpoint to get pipelines visibility for a role
- Added `PUT /roles/:id/pipelines` endpoint to update pipelines visibility for a role
- Added `GET /activities/collection` endpoint to fetch all activities with cursor pagination
- Added `GET /deals/collection` endpoint to fetch all deals with cursor pagination

## [18.1.4] - 2023-02-13
### Removed
- Removed `name` body parameter from `POST /v1/users` based on this [post](https://developers.pipedrive.com/changelog/post/removal-of-fields-from-users-api).

## [18.1.3] - 2023-02-08
### Fixed
- Updated `limit` description for `GET /v1/callLogs`
- Updated `activity_id` description for `POST /v1/callLogs`
- Added `next_start` field in the `GET /v1/callLogs` response example

## [18.1.2] - 2023-02-02
### Fixed
- Added missing OAuth scopes for PermissionSets, Roles, and Users API endpoints

## [18.1.1] - 2023-01-25
### Fixed
- Updated `user_id` description for `POST /webhooks/`
### Fixed
- Adds support for snake_case query params reported in pipedrive/client-nodejs#410

## [18.1.0] - 2023-01-20
### Changed
- Removed `location_lat` and `location_long` fields from the following endpoints activity details response:
  - GET /v1/activities
  - GET /v1/activities/{id}
  - POST /v1/activities
  - PUT /v1/activities/{id}

### Fixed
- Fixed a typo in `GET /itemSearch/field`
- Fixed mistakenly documented response field for `GET /v1/deals/{id}/followers` from `person_id` to `deal_id`.

### Added
- Optional `lead_id` parameter to `POST /v1/files`
- `lead_id` and `lead_name` to the `/v1/files` endpoints

### Removed
- Removed deprecated endpoints that will be deleted:
  - `GET /roles/{id}/roles`
- Removed `followers_count` from Product-related entities and endpoints based on this [post](https://developers.pipedrive.com/changelog/post/removal-of-codefollowers_countcode-response-field-from-products-endpoints-and-webhook). Changing the following endpoints:
  - GET /deals/{id}/products
  - GET /products
  - GET /products/{id}
  - POST /products
  - PUT /products/{id}

## [18.0.3] - 2023-01-11
### Updated dependencies
  - Updated `json5` from 2.2.1 to 2.2.3
  - Updated `qs` from 6.9.3 to 6.11.0
  - Updated `formidable` from 2.0.1 to 2.1.1
  - Updated `decode-uri-component` from 0.2.0 to 0.2.2
  - Updated `minimatch` from 3.0.4 to 3.1.2
  - Updated `mocha` from 8.4.0 to 10.1.0

## [18.0.2] - 2022-12-22
### Fixed
- Fixed a typo in `GET /itemSearch/field`

## [18.0.1] - 2022-12-15
### Fixed
- Move @babel/runtime from devDependencies to dependencies to fix a runtime error

## 18.0.0
### Security
- Removed `.instance` static property from sdk client to prevent race conditions when using it as a singleton.
See the updated examples in the readme to get an overview of the necessary code changes.

## 17.5.2
### Changed
- Updated endpoint descriptions to warn about permanently removing deleted entities:
  - `DELETE /activities`
  - `DELETE /activities/{id}`
  - `DELETE /deals`
  - `DELETE /deals/{id}`
  - `DELETE /files/{id}`
  - `DELETE /organizations`
  - `DELETE /organizations/{id}`
  - `DELETE /persons`
  - `DELETE /persons/{id}`
  - `DELETE /products/{id}`
- Updated `conditions` parameter description for `POST /filters` and `PUT /filters/{id}`

## 17.5.1
### Fixed
- Fixed custom field value (it should return null if the value is null)

## 17.5.0
### Changed
- Updated `type.params.pipeline_id` and `type.params.activity_type_id` description, type and response example for goals queries

## 17.4.0
### Changed
- Added `pipeline` and `stage` objects to the `related_objects` section in the following endpoints:
  - `GET /v1/deals`
  - `GET /v1/deals/{id}`
  - `GET /v1/organizations/{id}/deals`
  - `GET /v1/persons/{id}/deals`
  - `GET /v1/products/{id}/deals`
  - `POST /v1/deals`
  - `PUT /v1/deals/{id}`

## 17.3.1
### Changed
- Changed the content type to `application/json` in the following endpoints:
  - `POST /activityTypes`
  - `PUT /activityTypes/{id}`

## 17.3.0
### Changed
- Removed query `include_deleted_files` parameter for these endpoints based on this [post](https://developers.pipedrive.com/changelog/post/permanent-deletion-logic-for-6-core-entities)
  - `GET /files`
  - `GET /deals/{id}/files`
  - `GET /organizations/{id}/files`
  - `GET /persons/{id}/files`
  - `GET /products/{id}/files`

## 17.2.0
### Removed
- Removed deprecated endpoints that will be deleted:
  - `POST /users/{id}/roleAssignments`
  - `DELETE /users/{id}/roleAssignments`

## 17.1.5
### Changed
- Added and updated the descriptions of roles endpoints

## 17.1.4
### Changed
- Changed the content type to `application/json` in the following endpoints:
  - `DELETE /roles/{id}/assignments`
  - `POST /roles/{id}/settings`
  - `PUT /roles/{id}`
  - `POST /roles`
  - `POST /roles/{id}/assignments`
  - `PUT /users/{id}`

## 17.1.3
### Changed
- Updated `PUT /users/{:id}`: required parameter `active_flag` has no default value

## 17.1.2
### Changed
- Changed `PUT /goals/{id}` content type to `application/json`

## 17.1.1
### Changed
- Description for product requests

## 17.1.0
### Removed
- Removed deprecated endpoints that were deleted:
  - `GET /globalMessages`
  - `DELETE /globalMessages/{id}`

## 17.0.0
### Changed
- Updated `PUT /organizations/{id}`: parameter `name` is not required
- Updated `PUT /notes/{id}`: parameter `content` is not required
- Changed models related to the endpoints to reflect the changes

## 16.2.0
### Changed
- Removed `matches_filters` field from the POST `/deals` and PUT `/deals/{id}` endpoints response
- Description for `GET/v1/filters/helpers` endpoint
- Changed `POST /v1/users` request body type from `application/x-www-form-urlencoded` to `application/json`
- Added `access` field to responses from `GET /v1/users`, `GET /v1/users/{id}`, etc.
- Added optional `access` parameter and made `name` optional in `POST /v1/users`
- Added `app`, `type` and `description` fields to responses from `GET /v1/permissionSets` and `GET v1/permissionSets/{id}`
- Added optional `app` parameter to `GET /v1/permissionSets`
- Deprecated `is_admin` and `signup_flow_variation` fields in responses from `GET /v1/users`, `GET /v1/users/{id}`, etc.

## 16.1.0
### Added
- Added `person_id` and `organization_id` query parameters to GET `/v1/leads`

## 16.0.4
### Changed
- Description for api/v1/channels endpoints

## 16.0.3
### Fixed
- Fixed issue with custom monetary field currency

## 16.0.1
### Added
- Added restriction of maximum 16 conditions per filter.
### Changed
- Removed support for `NOT LIKE '%$%': does not contain, LIKE '%$': ends with, NOT LIKE '%$': does not end with` varchar and title filter conditions.

## 16.0.0
### Changed
- Changed `id` parameter data type to `string` for GET `/permissionSets/{id}` and GET `/permissionSets/{id}/assignments` endpoints
- Changed `id` field data type to `string` for response from GET `/permissionSets` and GET `/permissionSets/{id}` endpoints
- Changed `permission_set_id` field data type to `string` for response GET `/permissionSets/{id}/assignments` endpoints
- Removed `id` field from response for GET `/permissionSets/{id}/assignments` endpoints

## 15.0.3
### Changed
- Added deprecated flags to `GET /globalMessages` and `DELETE /globalMessages/{id}`

## 15.0.2
### Added
- Added `primary_email` field to response of `GET /v1/persons`, `GET /v1/persons/{id}` endpoints

## 15.0.1
### Changed
- Update the following dependencies:
  - `superagent`

## 15.0.0
### Fixed
- Renamed file with long name and it's class.

Old name:

AnyOfRecentsActivityRecentsActivityTypeRecentsDealRecentsFileRecentsFilterRecentsNoteRecentsPersonRecentsOrganizationRecentsPipelineRecentsProductRecentsStageRecentsUser

New name:

AnyOfRecents

## 14.0.1
### Fixed
- Updated `PUT /persons/{id}`: parameter `name` is not required

## 14.0.0
### Changed
- Moved `v1/teams*` endpoints to `v1/legacyTeams*` as they're being deprecated because we are preparing for an upgraded version of the Teams API, which requires migrating the current functionality to a new path URL `v1/legacyTeams*`.
  The functionality and [OAuth scopes](https://pipedrive.readme.io/docs/marketplace-scopes-and-permissions-explanations) of all the Teams API endpoints will remain the same.

## 13.3.4
### Changed
- Updated `PUT /productFields/{id}`: parameter `name` is not

## 13.3.3
### Changed
- Added babel/runtime to dependencies

## 13.3.2
### Changed
- Moved the following dependencies to devDependencies:
  - `@babel/cli`
  - `@babel/runtime`
  - `jest-environment-node`

## 13.3.1
### Fixed
- Date formatting in responses in the following entities and their respective fields:
  - **activities**: `due_date`
  - **deals**: `expected_close_date`
  - **leads**: `expected_close_date`
  - **subscriptions**: `due_at`, `start_date`, `end_date`

Those fields will be formatted as "2020-07-13" instead of "2020-07-13T00:00:00.000Z" in the request response.

## 13.3.0
### Added
- Added `GET /billing/subscriptions/addons` endpoint

## 13.2.9
### Changed
- Added missing oauth scopes to /products/{id}/permittedUsers endpoint

## 13.2.8
### Fixed
- Changed rotten_flag type to boolean in `StagesApi`

## 13.2.7
### Changed
- Added `everyone` parameter to `GET /v1/stages/{id}` endpoint
- Updated `/v1/deals` endpoint `stage_id` and added `pipeline_id` descriptions

## 13.2.6
### Changed
- Updated `POST /products`: parameter `name` is required
- Updated `PUT /deals/:dealId/products`: parameter `quantity` and `item_price` are required
- Updated `POST /deals/:dealId/products`: parameter `quantity` and `item_price` are required
-

## 13.2.5
### Changed
- Updated `POST /notes`: parameter `content` is required
- Updated `POST /organizations`: parameter `name` is required
- Updated `POST /persons`: parameter `name` is required
- Updated `DELETE /persons`: parameter `ids` is required
- Updated `visible_to` parameter for `POST /deals` and `PUT /deals/{id}` to include type `number`
- Updated `visible_to` parameter for `POST /persons` and `PUT /persons/{id}` to include type `number`
- Updated `visible_to` parameter for `POST /organizations` and `PUT /organizations/{id}` to include type `number`

## 13.2.4
### Fixed
- Added quotation marks to fix formatting for Organizations endpoint `visible_to` parameter
- Updated `prices` parameter description in Products endpoint

## 13.2.3
### Changed
- Update `visible_to` parameter for `POST /deals` and `PUT /deals/{id}`. Differentiate options by plans
- Update `visible_to` parameter for `POST /persons` and `PUT /persons/{id}`. Differentiate options by plans
- Update `visible_to` parameter for `POST /organizations` and `PUT /organizations/{id}`. Differentiate options by plans

## 13.2.1
### Fixed
- Fixed wrong field name normalization for custom fields keys

## 13.2.0
### Changed
- Deprecate /v1/mailbox/mailMessages/{id} & /v1/mailbox/mailThreads/{id} response data property write_flag

## 13.1.3
### Fixed
- Fix replaceCamelCaseObj is not defined reference issue in ApiClient

## 13.1.2
### Fixed
- Styling fixes: capitalization, tutorial links' texts, code-highlighting in descriptions

## 13.1.1
### Changed
- Changed person-related endpoints to include `marketing_status` body parameter: `POST /v1/persons`, `PUT /v1/persons/{id}`

## 13.1.0
### Fixed
- Fixed runtime error for `FilesApi.addFile`
- Fixed missing required parameters check
- Fixed camelCase support for application/json endpoints

## 13.0.12
### Fixed
- Fixed capitalization, punctuation, grammar, articles in all endpoint descriptions

## 13.0.11
### Added
- Added leadField to field_type options for `GET /v1/itemSearch/field`

## 13.0.10
### Fixed
- Fix `POST /organizationRelationships` 'required' labels not showing

## 13.0.9
### Added
- Added `tax` parameter on add product to the deal.
* POST /v1/deals/{id}/products
* PUT /v1/deals/{id}/products/{product_attachment_id}
- Improved `follower_id` description
* DELETE /v1/products/{id}/followers/{follower_id}

## 13.0.8
### Changed
- Improve Products `price` description

## 13.0.7
### Changed
- Changed/improve Products `visible_to` type, and differentiate options by plans
* POST /products
* PUT /products/{id}

## 13.0.6
### Fixed
- Fixed `POST /roles/{id}/settings` `value` parameter description
### Added
- Added type to `POST /roles/{id}/settings` `value` parameter
- Added description to `POST /roles/{id}/settings`

## 13.0.5
### Changed
- Changed Organization `custom_fields` type to a string array

## 13.0.4
### Fixed
- Fixed typo in `ids` query parameter description in GET /products

## 13.0.3
### Changed
- Changed/improved `subscription_url` body parameter description
* POST /webhooks

## 13.0.2
### Fixed
- Fixed items type for `email` and `phone` body parameters
* POST /persons

## 13.0.1
### Added
- Added `filter_id` to `GET /products` query parameters that was wrongfully removed in 0.1.18

## 13.0.0
### Removed
- Removed `int` type from `POST /v1/organizationFields` field_type values
- Removed `int` type from `POST /v1/personFields` field_type values
- Removed `int` type from `POST /v1/dealFields` field_type values

## 12.2.0
### Changed
- Changed notes and comments endpoints additional_data to match the correct pagination response
  structure
* GET /notes
* GET /notes/:id/comments

## 12.1.0
### Removed
* Removed deprecated endpoints that were deleted:
  * GET /deals/find
  * GET /persons/find
  * GET /organizations/find
  * GET /products/find
  * GET /searchResults
  * GET /searchResults/field

## 12.0.3
### Changed
- Changed addDeal POST endpoint to include required person_id or org_id

## 12.0.2
### Fixed
* Use /api/v1 path when accessing the API using company domain

## 12.0.1
### Fixed
* Fixed UNKNOWN_BASE_TYPE error related to updateStage

## 12.0.0
### Added
* Support for endpoints added and updated endpoints changed after March 31, 2021
* Support for multiple instances [issue #176](https://github.com/pipedrive/client-nodejs/issues/176)
* Convenience functions regarding OAuth 2.0 lifecycle including `buildAuthorizationUrl`, `authorize` and `refreshToken`
* Support for changing the host URL [issue #228](https://github.com/pipedrive/client-nodejs/issues/228)
* Support for both snake_case and camelCase in request parameters
* `UpdateProductResponse` for `PUT /products/{id}`
* `Team` (singular) schema for endpoints that deal with a single team
* Support for custom fields for `Content-Type: application/x-www-form-urlencoded` type requests
* Added note field to call logs.
* Added pagination parameters documentation for endpoints:
  * api/v1/DealFields#getDealFields
  * api/v1/OrganizationFields#getOrganizationFields
  * api/v1/PersonFields#getPersonFields
  * api/v1/ProductFields#getProductFields
### Changed
* Changed POST/PUT for a lot of endpoints to accept `application/json` instead of `application/x-www-form-urlencoded`
* Added required fields to the OrganizationRelationship and Notes POST endpoints
* Updated `MailThreadPut` schema to represent `object` in response instead of an `array`
* Updated description for `MailThreadOne`
* Split `Product` schema into `BaseProduct` and `ProductWithArrayPrices` or `ProductWithObjectPrices` to represent `prices` property with `array` type and `object` type respectively
* Use the new `ProductWithObjectPrices` in `UpdateProductResponse`
* `TeamSuccess` response schema to refer to `Team` (singular) instead of `Teams` (plural)
* Extended `DELETE /calllogs/{id}` security with `api_key` property.
* Extended `POST /callLogs/{id}/recordings` security with `api_key` property.
* Extended `GET /v1/roles/{id}/settings` response with `lead_default_visibility` property.
* Extended `POST /v1/roles/{id}/settings` request payload with  `lead_default_visibility` property.
* Deleted `MailThreads` and `MailMessages` from API operation groups and combined them under `Mailbox` group.
* Extracted `LeadLabels` and `LeadSources` API operation groups from `Leads` group.
* Deleted `MailThreads` and `MailMessages` from API operation groups and combined them under `Mailbox` group.
* Extracted `LeadLabels` and `LeadSources` API operation groups from `Leads` group.
* Updated documentation for search endpoint: include Lead as one of the possible returned entities in related objects
* Changed POST /v1/webhooks to accept `application/json` instead of `application/x-www-form-urlencoded` to reflect the reality
### Removed
* Deleted deprecated `note` field from all lead related documents.
* Deleted unused files (copied latest auto-generated version)
### Fixed
* Fixed GET /goals/:id/results `period.start` parameter description with specified possible dates
* Fixed GET /goals/:id/results `period.end` parameter description with specified possible dates
* Fixed `GET /goal/:id/results` error handling in cases when period.start or period.end dates are out of possible range
* Fixed `GET /goal/:id/results` error handling in case when there are no existing stages connected to specified goal
* Fixed typo in lead example response (`crrency` to `currency`)

[Unreleased]: https://github.com/pipedrive/api-docs/compare/v43.0.2...HEAD
[43.0.2]: https://github.com/pipedrive/api-docs/compare/v43.0.1...v43.0.2
[43.0.1]: https://github.com/pipedrive/api-docs/compare/v43.0.0...v43.0.1
[43.0.0]: https://github.com/pipedrive/api-docs/compare/v42.1.0...v43.0.0
[42.1.0]: https://github.com/pipedrive/api-docs/compare/v42.0.0...v42.1.0
[42.0.0]: https://github.com/pipedrive/api-docs/compare/v41.0.1...v42.0.0
[41.0.1]: https://github.com/pipedrive/api-docs/compare/v41.0.0...v41.0.1
[41.0.0]: https://github.com/pipedrive/api-docs/compare/v40.0.0...v41.0.0
[40.0.0]: https://github.com/pipedrive/api-docs/compare/v39.0.0...v40.0.0
[39.0.0]: https://github.com/pipedrive/api-docs/compare/v38.2.0...v39.0.0
[38.2.0]: https://github.com/pipedrive/api-docs/compare/v38.1.0...v38.2.0
[38.1.0]: https://github.com/pipedrive/api-docs/compare/v38.0.0...v38.1.0
[38.0.0]: https://github.com/pipedrive/api-docs/compare/v37.0.0...v38.0.0
[37.0.0]: https://github.com/pipedrive/api-docs/compare/v36.4.0...v37.0.0
[36.4.0]: https://github.com/pipedrive/api-docs/compare/v36.3.1...v36.4.0
[36.3.1]: https://github.com/pipedrive/api-docs/compare/v36.3.0...v36.3.1
[36.3.0]: https://github.com/pipedrive/api-docs/compare/v36.2.0...v36.3.0
[36.2.0]: https://github.com/pipedrive/api-docs/compare/v36.1.2...v36.2.0
[36.1.2]: https://github.com/pipedrive/api-docs/compare/v36.1.1...v36.1.2
[36.1.1]: https://github.com/pipedrive/api-docs/compare/v36.1.0...v36.1.1
[36.1.0]: https://github.com/pipedrive/api-docs/compare/v36.0.1...v36.1.0
[36.0.1]: https://github.com/pipedrive/api-docs/compare/v36.0.0...v36.0.1
[36.0.0]: https://github.com/pipedrive/api-docs/compare/v35.1.2...v36.0.0
[35.1.2]: https://github.com/pipedrive/api-docs/compare/v35.1.1...v35.1.2
[35.1.1]: https://github.com/pipedrive/api-docs/compare/v35.1.0...v35.1.1
[35.1.0]: https://github.com/pipedrive/api-docs/compare/v35.0.0...v35.1.0
[35.0.0]: https://github.com/pipedrive/api-docs/compare/v34.0.1...v35.0.0
[34.0.1]: https://github.com/pipedrive/api-docs/compare/v34.0.0...v34.0.1
[34.0.0]: https://github.com/pipedrive/api-docs/compare/v33.9.0...v34.0.0
[33.9.0]: https://github.com/pipedrive/api-docs/compare/v33.8.0...v33.9.0
[33.8.0]: https://github.com/pipedrive/api-docs/compare/v33.7.2...v33.8.0
[33.7.2]: https://github.com/pipedrive/api-docs/compare/v33.7.1...v33.7.2
[33.7.1]: https://github.com/pipedrive/api-docs/compare/v33.7.0...v33.7.1
[33.7.0]: https://github.com/pipedrive/api-docs/compare/v33.6.2...v33.7.0
[33.6.2]: https://github.com/pipedrive/api-docs/compare/v33.6.1...v33.6.2
[33.6.1]: https://github.com/pipedrive/api-docs/compare/v33.6.0...v33.6.1
[33.6.0]: https://github.com/pipedrive/api-docs/compare/v33.5.0...v33.6.0
[33.5.0]: https://github.com/pipedrive/api-docs/compare/v33.4.3...v33.5.0
[33.4.3]: https://github.com/pipedrive/api-docs/compare/v33.4.2...v33.4.3
[33.4.2]: https://github.com/pipedrive/api-docs/compare/v33.4.1...v33.4.2
[33.4.1]: https://github.com/pipedrive/api-docs/compare/v33.4.0...v33.4.1
[33.4.0]: https://github.com/pipedrive/api-docs/compare/v33.3.0...v33.4.0
[33.3.0]: https://github.com/pipedrive/api-docs/compare/v33.2.0...v33.3.0
[33.2.0]: https://github.com/pipedrive/api-docs/compare/v33.1.1...v33.2.0
[33.1.1]: https://github.com/pipedrive/api-docs/compare/v33.1.0...v33.1.1
[33.1.0]: https://github.com/pipedrive/api-docs/compare/v33.0.1...v33.1.0
[33.0.1]: https://github.com/pipedrive/api-docs/compare/v33.0.0...v33.0.1
[33.0.0]: https://github.com/pipedrive/api-docs/compare/v32.2.1...v33.0.0
[32.2.1]: https://github.com/pipedrive/api-docs/compare/v32.2.0...v32.2.1
[32.2.0]: https://github.com/pipedrive/api-docs/compare/v32.1.0...v32.2.0
[32.1.0]: https://github.com/pipedrive/api-docs/compare/v32.0.0...v32.1.0
[32.0.0]: https://github.com/pipedrive/api-docs/compare/v31.6.0...v32.0.0
[31.6.0]: https://github.com/pipedrive/api-docs/compare/v31.5.0...v31.6.0
[31.5.0]: https://github.com/pipedrive/api-docs/compare/v31.4.0...v31.5.0
[31.4.0]: https://github.com/pipedrive/api-docs/compare/v31.3.0...v31.4.0
[31.3.0]: https://github.com/pipedrive/api-docs/compare/v31.2.1...v31.3.0
[31.2.1]: https://github.com/pipedrive/api-docs/compare/v31.2.0...v31.2.1
[31.2.0]: https://github.com/pipedrive/api-docs/compare/v31.1.0...v31.2.0
[31.1.0]: https://github.com/pipedrive/api-docs/compare/v31.0.0...v31.1.0
[31.0.0]: https://github.com/pipedrive/api-docs/compare/v30.11.0...v31.0.0
[30.11.0]: https://github.com/pipedrive/api-docs/compare/v30.10.0...v30.11.0
[30.10.0]: https://github.com/pipedrive/api-docs/compare/v30.9.1...v30.10.0
[30.9.1]: https://github.com/pipedrive/api-docs/compare/v30.9.0...v30.9.1
[30.9.0]: https://github.com/pipedrive/api-docs/compare/v30.8.1...v30.9.0
[30.8.1]: https://github.com/pipedrive/api-docs/compare/v30.8.0...v30.8.1
[30.8.0]: https://github.com/pipedrive/api-docs/compare/v30.7.0...v30.8.0
[30.7.0]: https://github.com/pipedrive/api-docs/compare/v30.6.0...v30.7.0
[30.6.0]: https://github.com/pipedrive/api-docs/compare/v30.5.0...v30.6.0
[30.5.0]: https://github.com/pipedrive/api-docs/compare/v30.4.0...v30.5.0
[30.4.0]: https://github.com/pipedrive/api-docs/compare/v30.3.3...v30.4.0
[30.3.3]: https://github.com/pipedrive/api-docs/compare/v30.3.2...v30.3.3
[30.3.2]: https://github.com/pipedrive/api-docs/compare/v30.3.1...v30.3.2
[30.3.1]: https://github.com/pipedrive/api-docs/compare/v30.3.0...v30.3.1
[30.3.0]: https://github.com/pipedrive/api-docs/compare/v30.2.1...v30.3.0
[30.2.1]: https://github.com/pipedrive/api-docs/compare/v30.2.0...v30.2.1
[30.2.0]: https://github.com/pipedrive/api-docs/compare/v30.1.0...v30.2.0
[30.1.0]: https://github.com/pipedrive/api-docs/compare/v30.0.0...v30.1.0
[30.0.0]: https://github.com/pipedrive/api-docs/compare/v29.2.5...v30.0.0
[29.2.5]: https://github.com/pipedrive/api-docs/compare/v29.2.4...v29.2.5
[29.2.4]: https://github.com/pipedrive/api-docs/compare/v29.2.3...v29.2.4
[29.2.3]: https://github.com/pipedrive/api-docs/compare/v29.2.2...v29.2.3
[29.2.2]: https://github.com/pipedrive/api-docs/compare/v29.2.1...v29.2.2
[29.2.1]: https://github.com/pipedrive/api-docs/compare/v29.2.0...v29.2.1
[29.2.0]: https://github.com/pipedrive/api-docs/compare/v29.1.0...v29.2.0
[29.1.0]: https://github.com/pipedrive/api-docs/compare/v29.0.0...v29.1.0
[29.0.0]: https://github.com/pipedrive/api-docs/compare/v28.0.2...v29.0.0
[28.0.2]: https://github.com/pipedrive/api-docs/compare/v28.0.1...v28.0.2
[28.0.1]: https://github.com/pipedrive/api-docs/compare/v28.0.0...v28.0.1
[28.0.0]: https://github.com/pipedrive/api-docs/compare/v27.2.1...v28.0.0
[27.2.1]: https://github.com/pipedrive/api-docs/compare/v27.2.0...v27.2.1
[27.2.0]: https://github.com/pipedrive/api-docs/compare/v27.1.1...v27.2.0
[27.1.1]: https://github.com/pipedrive/api-docs/compare/v27.1.0...v27.1.1
[27.1.0]: https://github.com/pipedrive/api-docs/compare/v27.0.1...v27.1.0
[27.0.1]: https://github.com/pipedrive/api-docs/compare/v27.0.0...v27.0.1
[27.0.0]: https://github.com/pipedrive/api-docs/compare/v26.0.0...v27.0.0
[26.0.0]: https://github.com/pipedrive/api-docs/compare/v25.0.0...v26.0.0
[25.0.0]: https://github.com/pipedrive/api-docs/compare/v24.2.0...v25.0.0
[24.2.0]: https://github.com/pipedrive/api-docs/compare/v24.1.1...v24.2.0
[24.1.1]: https://github.com/pipedrive/api-docs/compare/v24.1.0...v24.1.1
[24.1.0]: https://github.com/pipedrive/api-docs/compare/v24.0.0...v24.1.0
[24.0.0]: https://github.com/pipedrive/api-docs/compare/v23.4.3...v24.0.0
[23.4.3]: https://github.com/pipedrive/api-docs/compare/v23.4.2...v23.4.3
[23.4.2]: https://github.com/pipedrive/api-docs/compare/v23.4.1...v23.4.2
[23.4.1]: https://github.com/pipedrive/api-docs/compare/v23.4.0...v23.4.1
[23.4.0]: https://github.com/pipedrive/api-docs/compare/v23.3.0...v23.4.0
[23.3.0]: https://github.com/pipedrive/api-docs/compare/v23.2.5...v23.3.0
[23.2.5]: https://github.com/pipedrive/api-docs/compare/v23.2.4...v23.2.5
[23.2.4]: https://github.com/pipedrive/api-docs/compare/v23.2.3...v23.2.4
[23.2.3]: https://github.com/pipedrive/api-docs/compare/v23.2.2...v23.2.3
[23.2.2]: https://github.com/pipedrive/api-docs/compare/v23.2.1...v23.2.2
[23.2.1]: https://github.com/pipedrive/api-docs/compare/v23.2.0...v23.2.1
[23.2.0]: https://github.com/pipedrive/api-docs/compare/v23.1.0...v23.2.0
[23.1.0]: https://github.com/pipedrive/api-docs/compare/v23.0.0...v23.1.0
[23.0.0]: https://github.com/pipedrive/api-docs/compare/v22.10.1...v23.0.0
[22.10.1]: https://github.com/pipedrive/api-docs/compare/v22.10.0...v22.10.1
[22.10.0]: https://github.com/pipedrive/api-docs/compare/v22.9.0...v22.10.0
[22.9.0]: https://github.com/pipedrive/api-docs/compare/v22.8.2...v22.9.0
[22.8.2]: https://github.com/pipedrive/api-docs/compare/v22.8.1...v22.8.2
[22.8.1]: https://github.com/pipedrive/api-docs/compare/v22.8.0...v22.8.1
[22.8.0]: https://github.com/pipedrive/api-docs/compare/v22.7.0...v22.8.0
[22.7.0]: https://github.com/pipedrive/api-docs/compare/v22.6.1...v22.7.0
[22.6.1]: https://github.com/pipedrive/api-docs/compare/v22.6.0...v22.6.1
[22.6.0]: https://github.com/pipedrive/api-docs/compare/v22.5.0...v22.6.0
[22.5.0]: https://github.com/pipedrive/api-docs/compare/v22.4.0...v22.5.0
[22.4.0]: https://github.com/pipedrive/api-docs/compare/v22.3.0...v22.4.0
[22.3.0]: https://github.com/pipedrive/api-docs/compare/v22.2.0...v22.3.0
[22.2.0]: https://github.com/pipedrive/api-docs/compare/v22.1.0...v22.2.0
[22.1.0]: https://github.com/pipedrive/api-docs/compare/v22.0.2...v22.1.0
[22.0.2]: https://github.com/pipedrive/api-docs/compare/v22.0.1...v22.0.2
[22.0.1]: https://github.com/pipedrive/api-docs/compare/v22.0.0...v22.0.1
[22.0.0]: https://github.com/pipedrive/api-docs/compare/v21.2.0...v22.0.0
[21.2.0]: https://github.com/pipedrive/api-docs/compare/v21.1.0...v21.2.0
[21.1.0]: https://github.com/pipedrive/api-docs/compare/v21.0.0...v21.1.0
[21.0.0]: https://github.com/pipedrive/api-docs/compare/v20.5.2...v21.0.0
[20.5.2]: https://github.com/pipedrive/api-docs/compare/v20.5.1...v20.5.2
[20.5.1]: https://github.com/pipedrive/api-docs/compare/v20.5.0...v20.5.1
[20.5.0]: https://github.com/pipedrive/api-docs/compare/v20.4.0...v20.5.0
[20.4.0]: https://github.com/pipedrive/api-docs/compare/v20.3.0...v20.4.0
[20.3.0]: https://github.com/pipedrive/api-docs/compare/v20.2.0...v20.3.0
[20.2.0]: https://github.com/pipedrive/api-docs/compare/v20.1.1...v20.2.0
[20.1.1]: https://github.com/pipedrive/api-docs/compare/v20.1.0...v20.1.1
[20.1.0]: https://github.com/pipedrive/api-docs/compare/v20.0.2...v20.1.0
[20.0.2]: https://github.com/pipedrive/api-docs/compare/v20.0.1...v20.0.2
[20.0.1]: https://github.com/pipedrive/api-docs/compare/v20.0.0...v20.0.1
[20.0.0]: https://github.com/pipedrive/api-docs/compare/v19.1.0...v20.0.0
[19.1.0]: https://github.com/pipedrive/api-docs/compare/v19.0.1...v19.1.0
[19.0.1]: https://github.com/pipedrive/api-docs/compare/v19.0.0...v19.0.1
[19.0.0]: https://github.com/pipedrive/api-docs/compare/v18.1.4...v19.0.0
[18.1.4]: https://github.com/pipedrive/api-docs/compare/v18.1.3...v18.1.4
[18.1.3]: https://github.com/pipedrive/api-docs/compare/v18.1.2...v18.1.3
[18.1.2]: https://github.com/pipedrive/api-docs/compare/v18.1.1...v18.1.2
[18.1.1]: https://github.com/pipedrive/api-docs/compare/v18.1.0...v18.1.1
[18.1.0]: https://github.com/pipedrive/api-docs/compare/v18.0.3...v18.1.0
[18.0.3]: https://github.com/pipedrive/api-docs/compare/v18.0.2...v18.0.3
[18.0.2]: https://github.com/pipedrive/api-docs/compare/v18.0.1...v18.0.2
[18.0.1]: https://github.com/pipedrive/api-docs/compare/v1.0.0...v18.0.1
