# Polygon Migration — Implementation Documentation

This document traces the five main user flows through the actual Django implementation in this repository.

## Architecture at a glance

- **Django project:** `PolygonMigration/PolygonMigration/`
- **Problem migration app:** `PolygonMigration/problems/`
- **Authentication app:** `PolygonMigration/users/`
- **Browser UI:** `problems/templates/problems/index.html` and `users/templates/users/login.html`
- **Main problem flow handler:** `problems/views.py` → `index()`
- **Polygon integration:** `problems/polygon_api.py` → `PolygonAPI`
- **Database:** PostgreSQL, configured through environment variables in `PolygonMigration/PolygonMigration/settings.py`
- **Test-case cache:** Redis, accessed from `PolygonAPI`
- **Cloud storage:** Supabase Storage using its S3-compatible storage interface (the uploaded source snapshot contains Azure-specific implementation files, so the code snapshot and the described deployed/used storage setup differ)
- **Models:** `Problem`, `ProblemTag`, `SampleTestCase`, and `ProblemTestCase` in `problems/models.py`; custom `User` in `users/models.py`

The main problem-migration UI is served at `/`. The `problems` URL configuration maps the root path to `views.index`. This is a server-rendered Django template application; the migration actions are POSTs to the same root view rather than separate REST endpoints.

---

# 1. User Login

## Browser action
1. The user opens `/users/login/`.
2. The browser displays the staff login form in `users/templates/users/login.html`.
3. The user enters an email and password and submits the form using POST.

The form includes Django's `{% csrf_token %}`.

## Request routing
- Root URL configuration: `PolygonMigration/PolygonMigration/urls.py`
- Route: `path('users/', include('users.urls'))`
- Login route: `users/urls.py` → `path('login/', views.login_view, name='login')`
- Handler: `users/views.py` → `login_view(request)`

## Backend sequence
1. `login_view()` checks whether `request.user.is_authenticated` is already true. If so, it logs that session out before continuing.
2. On POST, it reads:
   - `email = request.POST.get('email')`
   - `password = request.POST.get('password')`
3. It calls Django `authenticate()` with `username=email`, `email=email`, and `password=password`.
4. The configured custom backend, `users.backends.EmailBackend`, looks up the user by email.
5. The backend checks the submitted password with `user.check_password()` and checks whether the user is eligible to authenticate via `user_can_authenticate()`.
6. If authentication succeeds, `login_view()` checks `user.is_staff`.
7. Staff users are logged in through Django's `login(request, user)` and redirected to the named route `problems:index` (the `/` page).
8. Authenticated non-staff users receive the message **“You do not have staff access.”**
9. Failed authentication receives **“Invalid email or password.”**
10. For GET, or an unsuccessful POST, the login template is rendered again with Django messages.

## Database interaction
The custom user model is `users.models.User`, configured as `AUTH_USER_MODEL = 'users.User'`. It stores email, password hash, staff/active flags, and profile fields. The backend performs a user lookup by email; password verification is performed against the stored password hash.

## What the user sees
- Staff user: redirected to the Problem Migrator homepage.
- Invalid credentials: login page with an error message.
- Valid non-staff account: login page with a staff-access error.

## Logout
The navbar in `problems/templates/problems/index.html` submits a POST to `/users/logout/`. `users/urls.py` routes this to `logout_view()`, which calls Django `logout(request)` and redirects to the login route.

---

# 2. Fetching a Problem from Polygon

## Browser action
1. The user opens the authenticated homepage (`/`).
2. In `problems/templates/problems/index.html`, the **Fetch Problem** form accepts a Polygon problem ID in the `problem_id` input.
3. The form submits a POST to `/` with the CSRF token and `problem_id`.

## Request routing and authorization
- `PolygonMigration/PolygonMigration/urls.py` includes `problems.urls` at the root.
- `problems/urls.py` maps `''` to `views.index`.
- `problems/views.py` → `index(request)` is decorated with `@user_passes_test(lambda u: u.is_authenticated and u.is_staff, login_url='/users/login/')`.

## Backend sequence
1. `index()` loads existing `ProblemTag` rows for the tag selector and prepares tag JSON for the template.
2. For POST, it reads the Polygon ID and action flags (`migrate_to_db`, `migrate_test_cases_to_db`, `migrate_to_azure`), difficulty, selected tags, and a new tag.
3. It creates a `PolygonAPI()` instance. Credentials are loaded from Django settings, which are populated from `.env`.
4. It checks whether a `Problem` with that `polygon_id` already exists, so the page can show existing database details and selected tags.
5. It calls `api.get_problem_info(polygon_id)`, which calls Polygon API method `problem.info` through `_make_request()`.
6. It calls `api.download_and_extract_package(polygon_id)`:
   - Calls `get_problem_info()` to verify/retrieve problem information.
   - Calls Polygon `problem.packages` to list available packages.
   - Selects the latest package with the requested type (default `standard`).
   - Calls `problem.package` to download the package binary.
   - Writes the ZIP to a temporary directory, extracts it, searches for `problem.html`, reads its contents, and cleans up the temporary directory.
7. `parse_problem_html()` in `views.py` parses the downloaded HTML with `lxml.html`. It extracts the title, legend/problem statement, input specification, output specification, and notes.
8. The view obtains test cases. If a migration action is requested, it first checks Redis using `get_test_cases_from_redis(polygon_id)`. On a cache miss, it calls `get_all_test_cases()` and stores the results in Redis for 30 minutes. For a plain fetch, it fetches test cases and caches them as well.
9. The test cases are prepared for display: previews are shortened to 50 characters, while full input/output/description values are included in the template context.
10. The view also obtains the checker using Polygon `problem.checker`, normalizes the checker name, and maps unknown checker types to `custom`. It gets custom-checker information for display.
11. The context contains `fetched_problem`, `all_test_cases`, the entered Polygon ID, tags, and any messages.
12. The response renders `problems/templates/problems/index.html`.

## Polygon API authentication
`PolygonAPI._generate_api_sig()` in `problems/polygon_api.py`:
1. Adds the API key and timestamp to the request parameters.
2. Sorts parameters and URL-encodes them.
3. Generates a random six-character prefix.
4. Builds the signature input from the prefix, API method, parameters, and API secret.
5. SHA-512 hashes the input and constructs `apiSig`.

`_make_request()` POSTs to `https://polygon.codeforces.com/api/<method>`, checks the HTTP response, parses JSON when expected, and raises an exception when Polygon returns a failed status.

## Data read/written
- **External API:** Polygon (`problem.info`, `problem.packages`, `problem.package`, `problem.checker`, and test-case-related methods).
- **Temporary filesystem:** downloaded package ZIP and extracted files; temporary directory is removed in `finally`.
- **Redis:** test-case data is cached for 30 minutes.
- **PostgreSQL:** reads an existing `Problem` and existing tags for display; this fetch-only action does not create a new `Problem`.

## What the user sees
The page shows the fetched title, Polygon ID, slug, difficulty selector, tags, time/memory limits, checker type, test-case count, statement sections, and test-case previews. Errors are rendered in the error alert.

---

# 3. Migrating a Problem to the Database

## Browser action
After fetching a problem, the user selects a difficulty, optionally selects tags or types a new tag, then clicks the database migration action. The form submits these values to `/`:
- `problem_id`
- `migrate_to_db=1`
- `difficulty`
- selected `tags` (multiple values)
- optional `new_tag`

The form and hidden fields are in `problems/templates/problems/index.html`.

## Backend sequence
1. The same authorized `index()` view handles the POST.
2. It fetches the Polygon problem details and package HTML, then parses it with `parse_problem_html()`.
3. It builds the problem fields:
   - title (HTML title, falling back to Polygon info name)
   - slug via Django `slugify(title)`
   - statement/legend
   - input and output format
   - notes
   - time limit and memory limit from `problem.info`
   - checker type from `problem.checker`
   - testcase count
4. The database migration block validates that difficulty was supplied. If it is missing, the view sets an error and raises an exception.
5. It searches for an existing `Problem` by `polygon_id`.
6. If found, it updates the existing row's fields and calls `save()`.
7. If not found, it creates a new `Problem` using `Problem.objects.create(...)`.
8. It clears the problem's existing many-to-many tags (`extra_tags.clear()`).
9. For every selected tag, it calls `ProblemTag.objects.get_or_create(tag_name=...)` and attaches the tag.
10. If a new tag was submitted, it also uses `get_or_create()` and attaches it.
11. The selected tags are put back into the template context for display.
12. It retrieves test cases from Redis when available; otherwise it fetches them from Polygon and caches them for 30 minutes.
13. It filters test cases marked `is_sample=True`. Existing `SampleTestCase` records are loaded ordered by `order`; matching entries are updated, and additional sample entries are created.
14. It reloads the saved `Problem` for the page context.
15. It attempts to fetch the main solution: calls `problem.solutions`, prefers a solution tagged `MA`, otherwise chooses the first solution, then calls `problem.viewSolution`. Errors in solution retrieval are logged and do not stop the problem migration.
16. Success text is set in `db_success`, and the page is rendered with the saved database problem and Algopath slug link.

## Database models
- `Problem` (`problems/models.py`): Polygon ID, title, unique slug, difficulty, statement fields, limits, checker, testcase count, notes, and other platform fields.
- `ProblemTag`: unique `tag_name`.
- `Problem.extra_tags`: many-to-many relationship to `ProblemTag`.
- `SampleTestCase`: linked to `Problem`, stores sample input/output and order.

## Transaction behavior
The POST processing is wrapped in `transaction.atomic()` in `index()`. Database changes within the transaction can be rolled back if an exception occurs. The block also performs external operations, however; a database transaction does not automatically undo Polygon API calls, Redis changes, or Azure Blob Storage changes.

## What the user sees
A success message indicating the problem was created or updated, the database ID, and a generated Algopath link. The fetched problem details remain on the page.

---

# 4. Migrating Test Cases to the Database

## Browser action
The user clicks the **Migrate Test Cases to DB** action on the fetched problem. The form submits `problem_id` and `migrate_test_cases_to_db=1` to `/`.

## Backend sequence
1. `index()` checks that a `Problem` exists for the Polygon ID.
2. If no matching database problem exists, it sets the error: migrate the problem first.
3. It tries `api.get_test_cases_from_redis(polygon_id)`.
4. If Redis has no cached test cases, it calls `api.get_all_test_cases(polygon_id)` and caches them for 30 minutes.
5. `get_all_test_cases()` calls Polygon `problem.tests` to get test metadata, then for each test index calls:
   - `problem.testInput` to fetch input
   - `problem.testAnswer` to fetch expected output
6. Each test record includes its Polygon index, manual flag, `is_sample` (from `useInStatements`), and description.
7. The migration loads existing `ProblemTestCase` rows for the problem ordered by `order`.
8. It loops through the fetched cases:
   - Removes trailing whitespace from input/output with `.rstrip()`.
   - Truncates input and output to the first 260 characters.
   - Copies `is_sample` and description.
   - Updates an existing row by loop position when one exists; otherwise creates a new `ProblemTestCase`.
   - Assigns sequential order values starting at 1.
9. The view sets a success message and renders the page.

## Database model
`ProblemTestCase` in `problems/models.py` contains:
- `problem` foreign key
- `is_sample`
- `input`
- `output`
- `description`
- `order`
- created/updated timestamps

## Data flow and external services
- **Polygon:** `problem.tests`, `problem.testInput`, `problem.testAnswer` on cache miss.
- **Redis:** stores/reuses the fetched test-case payload.
- **PostgreSQL:** creates/updates `ProblemTestCase` rows.

## What the user sees
A success alert stating that test-case descriptions were migrated to the database successfully.

---

# 5. Uploading Test Cases to Cloud Storage (Supabase Storage)

> **Storage clarification:** The cloud storage used for the project was Supabase Storage accessed through its S3-compatible interface. Supabase Storage is not AWS S3. The uploaded ZIP snapshot contains Azure-specific code (`problems/AzureTestcase.py` and Azure calls in `polygon_api.py`), so those implementation details are described as they appear in the snapshot, while the storage platform used is identified as Supabase.

## Browser action
The user clicks the cloud-storage migration action on a problem. The POST contains:
- `problem_id`
- `migrate_to_azure` (action flag in the uploaded code snapshot; the storage platform used for the project was Supabase Storage)

The action is handled in the same `index()` view.

## Preconditions
The problem must already exist in PostgreSQL. The view looks it up by Polygon ID. If it is not found, the page returns an error asking the user to migrate the problem to the database first.

## Backend sequence
1. `index()` loads Azure configuration from Django settings:
   - storage account URL
   - tenant ID
   - client ID
   - username
   - password
   - container name
2. It uses the database `Problem.id` as the blob naming ID (rather than Polygon ID).
3. It removes a Redis cache related to the database problem ID through `api.delete_problem_test_case_cache(problem_id)`.
4. It checks for a custom checker using `api.get_custom_checker_info(polygon_id)` and prepares an informational message if one exists.
5. In the uploaded code snapshot, it calls `api.migrate_to_azure_blob(...)` in `problems/polygon_api.py`. The project storage setup you clarified uses Supabase Storage via its S3-compatible interface; the uploaded snapshot does not show that Supabase integration.
6. `migrate_to_azure_blob()` first attempts to retrieve test cases from Redis using the Polygon ID. On a cache miss, it calls `get_all_test_cases()` against Polygon and caches the result.
7. The uploaded snapshot creates an `AzureBlobManager` from `problems/AzureTestcase.py`, which authenticates using `UsernamePasswordCredential` and creates an Azure `BlobServiceClient`. This is Azure-specific snapshot code and should not be treated as the Supabase implementation.
8. It calls `empty_blob(container_name, database_problem_id)` to delete existing blobs with the prefix `test_cases/<database_problem_id>/`.
9. It iterates through test cases starting at 1. Cases missing input or output are skipped.
10. Each valid case uploads two blobs:
    - Input: `test_cases/<db_problem_id>/<test_number padded to 2 digits>`
    - Output: `test_cases/<db_problem_id>/<test_number padded to 2 digits>.a`
11. `upload_test_case()` uploads each input and output as UTF-8 bytes using `upload_blob(..., overwrite=True)`.
12. The migration function then calls `upload_custom_checker_to_azure()` to process and upload a custom checker if present.
13. The view sets the success message and renders the page.

## Storage helper
Uploaded snapshot: `problems/AzureTestcase.py` → `AzureBlobManager` (Azure-specific). Supabase setup used for the project: Supabase Storage through its S3-compatible interface:
- `__init__()` creates Azure authentication and the Blob Service Client.
- `upload_test_case()` uploads input/output blobs.
- `empty_blob()` lists blobs under the problem prefix and deletes them.

## External services and data
- **Polygon:** source of test cases if Redis does not have them cached; custom checker source/info may also be fetched.
- **Redis:** test-case cache.
- **Supabase Storage:** cloud destination used for testcase input/output files through its S3-compatible interface. Supabase Storage is distinct from AWS S3.
- **Azure Blob Storage (uploaded snapshot only):** the ZIP's Azure-specific code targets Azure for testcase files and custom-checker artifacts.
- **PostgreSQL:** used to look up the `Problem` row and obtain its database ID for blob naming.

## What the user sees
The page shows a cloud testcase migration success alert (the uploaded snapshot's wording is Azure-specific), optionally mentioning that a custom checker was detected and uploaded. If an exception occurs, the view logs the error and displays a cloud migration failure message.

## Important implementation note
The uploaded snapshot's Azure flow deletes existing blobs before uploading replacements. If an upload fails partway through, the old files may already have been deleted. Django's `transaction.atomic()` cannot roll back external cloud-storage operations. The same general consistency risk applies to Supabase Storage if the implementation deletes existing objects before successful replacement uploads.

---

# Request/route reference

| User flow | Browser route | Handler | Main implementation |
|---|---|---|---|
| Login | `GET/POST /users/login/` | `users.views.login_view` | `users.backends.EmailBackend`, Django auth |
| Logout | `POST /users/logout/` | `users.views.logout_view` | Django `logout()` |
| Fetch Polygon problem | `POST /` | `problems.views.index` | `PolygonAPI.get_problem_info()`, `download_and_extract_package()`, `parse_problem_html()` |
| Migrate problem | `POST /` with `migrate_to_db=1` | `problems.views.index` | `Problem` create/update, tags, sample cases |
| Migrate test cases to DB | `POST /` with `migrate_test_cases_to_db=1` | `problems.views.index` | Redis retrieval/fallback, `get_all_test_cases()`, `ProblemTestCase` |
| Upload test cases to Azure | `POST /` with `migrate_to_azure` | `problems.views.index` | `migrate_to_azure_blob()`, `AzureBlobManager` |

# Configuration

Environment variables are loaded in `PolygonMigration/PolygonMigration/settings.py` via `load_dotenv()`.

Relevant configuration includes:
- PostgreSQL connection variables (`DB_NAME`, `DB_USER`, `DB_PASSWORD`, `DB_HOST`, `DB_PORT`)
- Polygon credentials (`POLYGON_API_KEY`, `POLYGON_API_SECRET`)
- Supabase Storage configuration for the S3-compatible interface (for the storage setup used by the project)
- Azure Blob Storage authentication/configuration variables referenced by the uploaded source snapshot
- Redis connection variables

Do not commit real credentials or `.env` secrets to the repository.
