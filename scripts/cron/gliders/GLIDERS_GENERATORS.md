# Generator reference (migrated legacy documentation)

For current paths, execution and rollout see [README.md](README.md#gliders-migration-and-operations).
Historical installation proposals below are retained as design context, not deployment instructions.

## Gliders mission catalogue

`gliders_catalogue.py` independently converts the four mission tables in the
legacy catalogue into `gliders/gliders-catalogue.json`, relative to the website
root. This contains mission metadata, **not** the generic image inventory schema;
do not add it to `FILE_PATH_CONFIG` or the generic API image-index configuration.
API integration is a separate task.

The source is `/mnt/oceancurrent/website/gliders/index.html`, published at
<https://oceancurrent.aodn.org.au/gliders/index.html>. A search of this repository
and its documented OceanCurrent pipeline found no maintained structured source
for this catalogue. Existing Gliders GIF/MP4 indexes describe assets, not mission
metadata. The parser uses Python's standard library `html.parser.HTMLParser`;
it does not fetch remote resources or inspect scientific files.

### JSON schema (version 1)

The top-level object contains `schema_version`, `source_url`, `missions` and
`orders`. `missions` is an array sorted by `id`, with one record per exact
published mission name and processing-version string. Optional scalar fields are
`null`; unavailable visualisations are empty arrays.

| Field | Meaning |
| --- | --- |
| `id` | URL-quoted exact `mission_name`, then `@`, then URL-quoted `processing_version` (or `unknown` when absent). Stable for that published name/version; independent of catalogue row numbering. |
| `mission_name` | Exact catalogue name, including historical case, leg and `_nrt` suffixes. |
| `mission_id` | Name with only the terminal `_nrt` removed, to associate NRT and non-NRT publications. Other suffixes remain significant. This is a catalogue identity, not a scientific deployment identifier. |
| `catalogue_numbers` | All original `N` values for this record, as numerically sorted strings. Identical rows sometimes have different numbers. |
| `processing_version` | Exact processing text with surrounding whitespace removed, e.g. `5.00`, `3.0.` or `5.`. Never converted to a number. |
| `is_nrt` | Boolean based on the catalogue's terminal `_nrt` naming convention. False means a non-NRT catalogue publication; it does not independently certify scientific quality or delayed-mode status. |
| `dates_raw` | Original deployment date text with whitespace normalised. Always retained, even when parsing fails. |
| `start_date`, `end_date` | ISO dates for recognised `DD Mon - DD Mon YYYY` ranges. The trailing year is the end year; a wrapped month uses the previous start year. Unrecognised or invalid ranges leave both null. No dates are inferred from mission names. |
| `latitude`, `longitude` | Signed decimal degrees: the catalogue's degrees south become negative latitude; degrees east retain their sign. Header units are checked before conversion. |
| `duration_days`, `distance_travelled_km` | Nonnegative numeric values from `days` and `km`. The latter is travelled distance, **not** distance alongshore to Darwin. Nonfinite and out-of-range numbers become null. |
| `glider_id` | Published glider identifier. |
| `visualisations` | `details` and `animations` arrays of `{ "label": "4", "url": "https://..." }`. Labels and linked targets are preserved, including available 4/12/30-day pages and MP4s; no missing periods are invented. |
| `temperature_salinity_url` | Published T-S reference: a legacy `missionTS/*.html` page, not an image. See `visualisations.temperature_salinity_image` below. |
| `scientific_data_url` | Published mission scientific data link only; null if absent. |

`orders` maps `deployment_date`, `mission_name`,
`distance_alongshore_to_darwin` and `event_based_sampling` to ordered arrays of
record IDs. These retain the first occurrence in each respective source table,
including its membership omissions. Event membership and alongshore ordering
must use these lists; no numeric distance-to-Darwin is inferred. Year headings
and totals are excluded. Repeated occurrences do not duplicate a record or its
position within a view. These orders may have different lengths.

### Local execution and tests

The generator, publisher and their tests require only the Python 3 standard library.
Both paths are required to prevent an accidental production run; the output's
parent directory must already exist. For example, using a local source copy:

```bash
python3 scripts/cron/gliders/gliders_catalogue.py \
  --input /tmp/gliders-index.html \
  --output /tmp/gliders-catalogue.json
uv run --project scripts/cron pytest -q scripts/cron/test_gliders_catalogue.py
uv run --project scripts/cron pytest -q scripts/cron/test_publish_gliders_catalogue.py
```

`-S` excludes site-packages, so both suites also run without BeautifulSoup.

The JSON fixture records the previous BeautifulSoup implementation's output; tests
compare both the complete parsed catalogue and generated bytes against it.

The standard library runner is also supported:

```bash
cd scripts/cron
PYTHONPATH=gliders python3 -S -m unittest test_gliders_catalogue test_publish_gliders_catalogue
```

`--source-url` optionally changes the base used to resolve relative links; local
input paths never become public URLs. Output is deterministic for identical
input and base URL, with no generated timestamp. The generator parses and
validates before writing, uses a temporary file alongside the output, then
atomically replaces the destination. Parsing, validation or replacement failures
leave the previous catalogue intact, remove the temporary file and exit nonzero.

### Production workflow and scheduling

Confirmed investigation: CSIRO publishes `gliders/index.html` to `webapp-prod-aws-syd`
through the `oceancurrent_website` rsync module rooted at `/mnt/oceancurrent/website`,
historically connecting from `140.79.40.143`. Publication intervals vary (roughly
two-hourly or daily); no fixed completion schedule or signal is confirmed. The image
scanner runs every two hours independently; legacy `index.php` reads the HTML.

**Agreed schedule: twice daily at 02:00 and 14:00, independently of the scanner.**
Manage a separate `po_gliders_catalogue` job through
`chef-private/data_bags/cronjobs`, registered in the webapp node's `cronjobs` list.
Use `minute: "0"`, `hour: "2,14"`, `shell: "/bin/bash"`, the verified execution user
(proposed `projectofficer`), existing operations `mailto` and `monitored: true`.
Its command should source the verified job environment and run the command below.
Configure a 15-minute timeout separately in `chef-private`. These check times do
not imply upstream completion. No production cron configuration is changed here.

### Publication

In production, `run_gliders.sh` downloads both Python modules from one `main`
revision and runs them; see [README.md](README.md). No additional Python packages
are required for Gliders. `projectofficer` is the proposed user; confirm source
readability and permissions to write temporary files and replace JSON in the
destination directory. No file lock is required or created.

To run the publisher by hand from the repository root:

```bash
python3 scripts/cron/gliders/publish_gliders_catalogue.py \
  --input /mnt/oceancurrent/website/gliders/index.html \
  --output /mnt/oceancurrent/website/api/gliders/gliders-catalogue.json \
  --stability-seconds 30
```

Each check compares HTML bytes across a configurable observation window (default
30 seconds), aborts before parsing if they or the file identity/stat change, and
checks again before publication. Changes are detected even with preserved mtimes;
resulting JSON content determines whether a write is needed. No timestamp-only
shortcut or persistent change-tracking state is used.

The 30-second window is an initial heuristic, **not proof of completion**: an
incomplete transfer can pause longer, or restart after the final check. Coordinate
with the upstream publisher for stronger serialization/completion guarantees.
`--source-complete` skips the wait only for an explicitly confirmed manual run.

The publisher validates schema version 1, mission identifiers, metadata and all
four order lists, including unique IDs, valid ordering references and nonempty
main views. Missing tables, unexpected columns/units and conflicting metadata fail
parsing; the event view may be empty. As in the generator, incomplete or unrecognised
individual rows are skipped. Structural checks cannot prove that all upstream
missions have arrived, even when the HTML is stable.

If no JSON exists, the first catalogue is published automatically after the same
validation, without manual bootstrapping. A valid existing catalogue is validated
before comparison. Valid increases and decreases in mission counts or individual
ordering lists are accepted, including upstream corrections or reorganisation.
Logs report previous/new mission counts and previous/new sizes and change status
for each ordering list, including reordering without a count change.

Unchanged JSON content is not rewritten, even if the existing formatting differs.
Changed content is written to a temporary file in the destination directory,
flushed and atomically replaced using the existing writer. Parsing, validation or
replacement failures preserve the previous output and clean up temporary files.
Corrupt existing JSON fails the run and must be recovered; it is never treated as
an ordinary first publication.

There is no file locking or prevention of overlapping executions. The team accepts
the small overlap risk with twice-daily checks and a normal runtime of about 30
seconds. Atomic replacement prevents partial JSON reads; it does not serialize
publishers or prevent all concurrent-update races. An overlapping run can overwrite
another run's newer result.

Logs on stderr include start/completion, paths, duration, counts, changes and
failures. Preserve stderr/status in existing mail/Nagios reporting: success
returns 0, failure 1, and invalid CLI syntax 2.

### Rsync deletion protection (required before deployment)

The writable module's local configuration has no explicit deletion/filter protection;
the upstream command and effective daemon settings remain unverified. Rsync deletion
could remove locally generated JSON absent from the sender. A local dry run confirmed
this for the JSON and atomic temporary files. Missing JSON is regenerated after
validation on the next successful check, but that does not prevent deletion or
protect an in-progress publication; polling is not deletion protection.

Coordinate receiver-side deletion protection **and** sender-side exclusion to prevent
overwrite. For a transfer rooted at the website directory, proposed rules are:

```text
--filter='P /gliders/gliders-catalogue.json*'
--filter='H /gliders/gliders-catalogue.json*'
--filter='P /gliders/.gliders-catalogue.json*'
--filter='H /gliders/.gliders-catalogue.json*'
```

Confirm paths/rule precedence against the actual transfer; test with `--dry-run`
and `--itemize-changes`, including its deletion options. A plain exclude can lose deletion
protection under `--delete-excluded`; explicit receiver protection is required
([rsync documentation](https://download.samba.org/pub/rsync/rsync.1#FILTER_RULES)).
Operations must implement/verify equivalent protections before enabling publication;
no upstream rsync configuration is changed here.

### First publication and recovery

The scheduled command above handles the first publication automatically. Before
enabling the separately managed Chef job, verify the standard library Python 3
interpreter, source readability, destination directory permissions, rsync deletion
protection and failure reporting. Optional manual inspection can use a completed
HTML copy and the local generator; no approved mission count is required.

On failure, inspect stderr and fix the source/environment/permissions. A changing
source is retried on the next scheduled check; manual retries use the same command.
If existing JSON is corrupt, preserve a copy and restore the last known valid
catalogue before retrying. Structural validation and a quiet observation window
cannot detect every incomplete source, so upstream coordination remains necessary.

### Remote and API verification

The inspected edge deployment configures `REMOTE_BASE_URL=https://oceancurrent.edge.aodn.org.au`;
`REMOTE_RESOURCE_PATH` defaults to `/resource/`. Its catalogue URL is
<https://oceancurrent.edge.aodn.org.au/resource/gliders/gliders-catalogue.json>.
Reconfirm actual deployed values before testing:

```bash
: "${REMOTE_BASE_URL:?}" "${REMOTE_RESOURCE_PATH:?}"
resource_url="${REMOTE_BASE_URL%/}/${REMOTE_RESOURCE_PATH#/}"
curl --fail --show-error --location "${resource_url%/}/gliders/gliders-catalogue.json"
curl --fail --show-error 'https://oceancurrent.edge.aodn.org.au/api/v1/gliders/missions?size=100'
```

Require HTTP 200, schema version 1 and metadata/orders matching the published JSON;
check API pagination, each order and an exact mission ID. Both edge URLs returned 404
on 2026-10-19, so availability has not been established. An endpoint 404 also requires
a deployment/routing check. For API 503, check the configured resource URL, upstream
status/JSON, publication logs, permissions and API fetch logs.

The API refresh interval is `GLIDERS_CATALOGUE_REFRESH_INTERVAL` (default `1h`): after
it elapses, a request triggers asynchronous refresh while serving cached data. Check
subsequent reads; failed initial loads retry on later requests. Always verify the
resource separately because a cached snapshot can conceal an upstream failure.

### Latest mission images (schema version 1 extension)

The current publication target is
`/mnt/oceancurrent/website/api/gliders/gliders-catalogue.json` (the earlier
`gliders/gliders-catalogue.json` examples above describe the initial proposal).
Continue using the existing publication pipeline and schedule; no additional
cronjob is needed for this extension.

Every generated mission has `visualisations.latest_images` with `4d`, `12d`
and `30d` keys. Values are verified website-root-relative GIF paths or `null`.
Consumers convert `/gliders/...gif` to `/resource/gliders/...gif` by prepending
`/resource`; do not prepend it to the existing absolute details/animation URLs.
The schema remains version 1 because this field is additive. The validator also
accepts a previous catalogue without the field during rollout.

Discovery uses the mission's actual details/animation links to identify window
folders and reads their `latest.html`. Captured legacy examples in
`fixtures/gliders_latest/` came from these resources on 2026-10-29:

- `https://oceancurrent.aodn.org.au/gliders/TwoRocks20260327_4d/latest.html`
- `https://oceancurrent.aodn.org.au/gliders/TasEastCoast20260922_nrt_4d/latest.html`

These pages have an unquoted `<IMG src=...gif>` plus PREV/NEXT/DATE INDEX
navigation. Only the displayed image is used. Symlinks to dated frame pages,
relative references and root-relative references are supported within that same
mission window. The resolver verifies stable file reads, GIF signature and
trailer, and rechecks optional URLs before publication. Missing, incomplete,
ambiguous, external or cross-window references yield `null`; no filename sort,
other mission, navigation frame or unlinked window is used as a substitute.
The filesystem tree must mirror the source URL under the input index directory.
A live tree can still change after the final check; this is not a transactional
snapshot of the upstream publisher.

Each existing publication run resolves images even when `index.html` is
unchanged. A frame URL change publishes a new catalogue; equal content leaves
the output untouched. Invalid mission metadata preserves the previous valid
catalogue. Optional image failures do not block valid metadata publication.

Deploy the API's optional-field support first, then the generator through the
existing process. After the next publication and API cache refresh, check
`/resource/api/gliders/gliders-catalogue.json`, both existing mission API endpoints, and
`/resource` plus each non-null image path. Inspect all available windows, a
missing-window mission and an NRT mission. No production deployment is performed
by these changes.

"Latest" means the frame selected by the upstream legacy page, not a guarantee
of recent observations. NRT missions can remain stale or cease updating. Freshness
also depends on upstream transfer, the existing publication schedule, the API
refresh interval and proxy/browser caching; no new freshness polling is added.

### Temperature-salinity diagrams (schema version 1 extension)

`temperature_salinity_url` is unchanged and still points at the legacy HTML
page, `https://oceancurrent.aodn.org.au/gliders/missionTS/<sl|sg>_<mission>.html`
(all 458 missions checked on 2026-11-09). The page displays a single static GIF
(the legacy `missionts.php` wrapper shows `/html/body/img[1]`, e.g.
`<img src="missionTS/sg_Bicheno20090422.gif">`). The diagram is one image per
mission version; it has no dates or time windows.

Every generated mission has `visualisations.temperature_salinity_image`, a
verified website-root-relative GIF path such as
`/gliders/missionTS/sl_TwoRocks20260327.gif`, or `null`. It reuses the
latest-image resolver on the linked `missionTS/*.html` page, with the same GIF,
stable-read, single-image, same-folder and pre-publication recheck rules. Only
links on the source host under `gliders/missionTS/` are read. Missing pages or
images, and changing resources, yield `null` and never block publication.
Consumers prepend `/resource`, as for `latest_images`. Previous catalogues
without the field remain valid.

Run the isolated Python checks with:

```bash
uv run --project scripts/cron pytest -q scripts/cron/test*gliders*.py
```

### Gliders year-map geographic index

`publish_gliders_yearmaps.py` publishes
`/mnt/oceancurrent/website/api/gliders/gliders-yearmaps.json`. It reads only immediate
HTML year-maps under `/mnt/oceancurrent/website/gliders/yearmaps/` and the local
`/mnt/oceancurrent/website/api/gliders/gliders-catalogue.json`. It never reads GIFs or
scans mission directories. The catalogue generator and its schema are unchanged.

The frontend fetches `/resource/api/gliders/gliders-yearmaps.json` through the existing
resource proxy. Schema version 1 contains `maps`, each with `id`, `year`,
`platform`, `variable`, `window`, `is_nrt`, `image_url`, and `deployments`. The
image URL is read from the original GIF attached to the HTML image map and is
null when the association cannot be verified. Each deployment
contains `mission_name`, `pixel_rect`, `bbox`, optional `plot_pixel_rects`, and the original mission
`url`. Pixel coordinates use `[x1,y1,x2,y2]` on the original GIF and identify
the first mission rectangle on the map and any subsequent mission rectangles on
the time plots. WGS84 bounds use `[west,south,east,north]` and apply to the map rectangle.
The figure and mission paths are website-root-relative. Prepend `/resource`
when opening them through the resource proxy.

Run the Gliders publisher after the generator reaches `main`, or wait for its
next scheduled run, before releasing Annual plots. Each run regenerates the
whole index from the legacy HTML, including all historical year-maps. Existing
schema version 1 files remain valid as publication baselines.

Run with saved real fixtures (no network or GIFs required):

```sh
python3 scripts/cron/gliders/publish_gliders_yearmaps.py \
  --input scripts/cron/tests/mnt/oceancurrent/website/gliders/generators/gliders_yearmaps \
  --catalogue scripts/cron/tests/mnt/oceancurrent/website/gliders/generators/gliders_yearmaps/catalogue.json \
  --output /tmp/gliders-yearmaps.json --source-complete
```

Both Python entry points accept these arguments; without arguments they use the
production paths above. The output parent must already exist and be writable.
The default stability observation is 30 seconds; `--source-complete` skips it
only for inputs known to be complete. HTML and catalogue snapshots are checked
again before publication, including directory additions/deletions. The existing
catalogue parser, mission-name convention, stable reader, catalogue validator
and atomic writer are reused. Invalid sources/baselines, write errors or a
previously published map disappearing preserve the previous file. Deterministic
ordering and semantic comparison avoid unchanged rewrites. Quiet files do not
prove upstream completion, and overlapping executions are not serialized.

#### Source identification and calibration

The real CSIRO HTML emits the geographic rectangle first for a mission, followed
by other clickable areas. The parser accepts an exact mission name in either
`title` or `alt`, checks the mission/window URL, and ignores later areas for the
same mission before reading their coordinates. SL*/SG* text labels are excluded.
Complete HTML and active map navigation are required. The original frontend's
reviewed Slocum panel is `[35,12,684,551]` for 2025/2026; the saved 2018 Seaglider
panel is `[26,0,619,435]`. These are pixel layout checks, not geographic
coefficients. Unknown year/platform layouts retain source rectangles but get
null bounds with an explicit log message. A first mission rectangle outside the
panel keeps its `pixel_rect` and link but gets `bbox: null` and a warning; it is not
a calibration anchor. Unknown naming combinations fail visibly;
unrelated files such as a directory `index.html` are ignored.

The calculation is ported from the former frontend `georeference.ts`, recovered
from local Git blob `c355b85c97ce503f3b88768e32d05e1081898d55`. The current frontend
branch had replaced it with fixed MVP marker sizes. Its original calculation
was executed in Node to produce the independent numeric reference in
`fixtures/gliders_yearmaps/frontend-reference.json`; Python tests compare fitted
coefficients, residuals and all successfully generated bounds against that data.

For each map independently, match mission names to catalogue coordinates.
Conflicting processing-version positions and missing coordinates cannot serve
as anchors. Fit rectangle centres `(x1+x2)/2`, `(y1+y2)/2` using ordinary least
squares: `x = ax*longitude + bx`, `y = ay*latitude + by`. Centre agreement is
validated rather than treated as exact. The original acceptance rules are:

- At least six distinct missions spanning at least 10 degrees in both axes.
- East/right and north/up axis orientation.
- Maximum fit error <= 0.75 pixels and RMS error <= 0.5 pixels.
- Maximum leave-one-mission-out prediction error <= 1 pixel. Every matched
  mission must pass; no outliers are silently removed.

Invert every rectangle corner with `longitude=(x-bx)/ax` and
`latitude=(y-by)/ay`, check WGS84 limits, and publish the enclosing bbox rounded
to six decimals. Rounding is for deterministic serialization, not a precision
claim. Individual deployment bounds are never hardcoded. If a map's own fit fails,
or its year/platform has no per-map panel, it can reuse a fixed transformation only
when its HTML draws on a GIF listed in `VERIFIED_IMAGES` (Slocum 2008-2026 and
2025/2026 NRT; Seaglider 2009-2018). Each mission then needs an in-panel rectangle
whose centre is within 1 pixel of its catalogue position, and the map's median offset
must be <= 0.5 pixels. Otherwise bounds stay null and the reason is logged; other
missions and maps can still be published.

Saved real source validation:

| Map | Anchors | Max fit / RMS / max held-out error (pixels) | Non-null bounds |
| --- | --- | --- | --- |
| `2025_sl_temp_04d` | 27 | 0.459 / 0.281 / 0.498 | 27 |
| `2026_sl_temp_04d_nrt` | 12 | 0.434 / 0.251 / 0.515 | 12 |
| `2018_sg_temp_04d` | 4 | too few for a per-map fit; fixed Seaglider layout, max 0.479 | 4 |

Thus 43 deployments are georeferenced. The Seaglider map uses its own reviewed
layout; no Slocum calibration is applied to Seaglider.
Independent source-image axis marks, not used in fitting, were measured at
longitudes 110,115,...,155 with x pixels
60,125,190,255,320,384,449,514,579,644, and latitudes -15,-20,...,-45 with y pixels
75,154,233,313,392,471,551. Both maps have these marks. Maximum axis disagreements
are 0.926/0.695 pixels (x/y) in 2025 and 0.880/0.734 in 2026. Tests check references
across the panel as well as the original frontend calculation. One pixel is
approximately 0.0773 degrees longitude or 0.0631 degrees latitude here; treat
these as display selection boxes, not scientific trajectory or survey bounds.
The accepted one-pixel validation tolerance is appropriate to the original
raster selection boxes and catalogue coordinates rounded to 0.01 degrees.

The frontend builds GeoJSON rings directly from non-null bboxes, retaining
geographic coordinates during zoom/pan, and opens original mission links for
image viewing. Null geometry is omitted, with empty/error/retry states; there is
no legacy HTML/GIF geometry fallback. The existing year/platform/mode selection
is preserved, with variable/window filtering performed on the JSON as well.

The existing Chef cron remains at 02:00/14:00 with independent publisher
executions, statuses and combined failure reporting. No new cron, endpoint,
production deployment or permission change is introduced.

```sh
uv run --project scripts/cron pytest -q scripts/cron/test*gliders*.py
# From chef-private:
python3 bin/test_gliders_workflow.py
```

### Complete temperature–salinity browsing index

The catalogue publisher also reads `gliders/missionTS/index.html`. The additive
`temperature_salinity_diagrams` array preserves that index's order and includes
historical diagrams absent from the mission catalogue. Entries contain `id`
(the HTML filename stem), `image_url` (a verified `/gliders/missionTS/*.gif`
path or null), and `mission_ids` (exact catalogue associations, possibly empty).
Unavailable images retain their place in the index. Duplicate links retain their
first position. Diagram images are rechecked before publication; an image that
becomes unavailable is published as null. An absent, unreadable, invalid or
changing index is logged and omitted, so valid mission updates still publish.
No additional cron job is required.

The API exposes the complete array as `{ "diagrams": [...] }` at
`GET /api/v1/gliders/ts-diagrams`, sharing the mission catalogue cache.
Old schema-version-1 catalogues remain valid for mission endpoints; the new
endpoint returns 503 until the publisher supplies a valid index. Invalid T-S
metadata is ignored by the API without disabling mission endpoints. Verify publication
and the endpoint before deploying the frontend navigation. Browsing is circular
and independent of deployment-table filters. The existing Gliders feature flag
continues to control frontend access.
