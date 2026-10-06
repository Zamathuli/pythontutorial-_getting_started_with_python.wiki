### Before we continue, let's review this feedback on our progress: Docs that don't match the API's behavior. For a documentation portfolio, these matter most, because a reviewer who tries your examples will notice.

1. **The 422 status text is wrong.** Your errors page and guide say `"Unprocessable Content"`, but the API actually returns `"status": "Unprocessable Entity"`. Both names are valid for 422 (the newer HTTP spec renamed it), but the example must match what the API sends.
2. **The 500 example shows a field that doesn't exist.** The errors page shows `"message": "An unexpected error occurred."`, but a real 500 returns only `{"code": 500, "status": "Internal Server Error"}`. Either remove `message` from the example or add an error handler that includes it.
3. **The README is out of date.** It still says the API provides only a health check, lists site management, validation, SQLAlchemy models, and migrations as *planned*, and says the tests only check the health endpoint. More importantly, its setup steps **skip `flask db upgrade`**, so anyone following the README instead of the Quickstart will get a "no such table" error on their first site request. Since the Quickstart now covers setup well, I'd shorten the README to an overview plus links into `docs/`.

### Code issues

4. **Timestamps lose their timezone.** You store timezone-aware UTC datetimes, but SQLite drops the timezone, so the API returns `"2026-10-01T12:59:12.723594"` with no offset. A client can't tell whether that's UTC or local time. A small custom column type fixes this without a database migration:

   python
   ```python
   from datetime import timezone
   from sqlalchemy import DateTime
   from sqlalchemy.types import TypeDecorator

   class UTCDateTime(TypeDecorator):
       impl = DateTime(timezone=True)
       cache_ok = True

       def process_result_value(self, value, dialect):
           if value is not None and value.tzinfo is None:
               value = value.replace(tzinfo=timezone.utc)
           return value
   ```

   Use `UTCDateTime` for `created_at` and `updated_at`, then update your doc examples to show the `+00:00` offset.
5. **`site_code` accepts blank and inconsistent values.** I created a site with `site_code: "  "` (just spaces), and `"pta-cbd-001"` was accepted as a separate site from `"PTA-CBD-001"`. Adding `validate.Regexp(r"^[A-Z0-9-]+$")` and trimming or uppercasing the value would protect uniqueness. Document the format rule on your concepts page too.
6. **Test gaps.** Your testing page lists "required site fields" in the test scope, but no test sends a request with a missing field. There are also no tests for PATCH or DELETE on a missing site, or for PATCH with invalid data. These are quick to add and make the scope list accurate.

### Still open from last time

- Plain `pytest` still fails with `ModuleNotFoundError: No module named 'app'`. The `pyproject.toml` with `pythonpath = ["."]` fixes it.
- The Swagger UI CDN URL is still unpinned (`swagger-ui-dist@5/` is safer).
- The docs require Python 3.14, but the project runs fine on 3.12 (that's what I tested with). Requiring the newest version shuts out readers unnecessarily; "3.12 or later" plus a CI matrix would be better.
- The database URI is hardcoded. That's fine locally, but read it from an environment variable before you get to deployment.

### Suggested next steps

Fix items 1 to 3 first, since they're quick and affect credibility. Then handle the timestamp and `site_code` fixes in one small PR with tests, and update the docs in the same PR, keeping your code, test, and docs habit going. After that, you're in a good position to publish the `docs/` folder as a site, since the content is now substantial enough to show off.


***


<html><head></head><body><p>This is strong, mostly accurate feedback. I checked it against the merged repository. We should pause the solar-panel resource and harden the site milestone first.</p><h2>Assessment</h2>


Item | Verdict | Recommended response
-- | -- | --
422 status text | Partly correct | Do not simply replace it without addressing Python-version differences
500 example | Correct | Remove message or implement a standard 500 handler
README | Correct | Update or shorten it immediately
Timestamp timezone | Correct | Add a robust UTC-aware SQLAlchemy type and tests
site_code validation | Correct | Normalize, validate, test, and document it
Test gaps | Correct | Add the missing endpoint tests
Plain pytest failure | Reasonable improvement | Add pyproject.toml
Unpinned Swagger UI | Correct | Pin Swagger UI to a version
Python 3.12 support | Good recommendation | Prove it through a CI matrix before documenting it
Environment-based database URI | Good recommendation | Implement before deployment; we can include it in hardening

<h2>Important Correction About 422</h2><p>The feedback is correct for Python 3.12, but our documentation is not simply “wrong.”</p><p>Python 3.12 calls status <code inline="">422</code> <strong>Unprocessable Entity</strong>. Python adopted the RFC 9110 name <strong>Unprocessable Content</strong> from Python 3.13 onward. Our project currently declares and tests against Python 3.14, which explains why we observed <strong>Unprocessable Content</strong>. (<a href="https://docs.python.org/3/library/http.html?utm_source=chatgpt.com" title="http — HTTP modules">Python 3.14.7 documentation</a>)</p><p>If we support Python 3.12 or later, the JSON <code inline="">status</code> text could differ across supported versions. A stable API should not expose version-dependent wording as part of its contract.</p><p>The best solution is to define a consistent error response ourselves and test it across the supported Python versions. Until then, clients should make decisions using the numeric <code inline="">422</code> code, not its text label.</p><h2>Confirmed Documentation Problems</h2><p>The <a href="https://github.com/ZainfoDevs/solar-site-monitoring-api/blob/main/README.md">README</a> is stale in several places:</p><ul><li><p>the project-status note mentions only the health endpoint</p></li><li><p><strong>Current Functionality</strong> omits the site API</p></li><li><p><strong>Planned Development</strong> still lists features already implemented</p></li><li><p>the test section mentions only the health test</p></li><li><p>the setup procedure does not apply the database migration</p></li></ul><p>I agree that the README should become a concise landing page and direct readers to the Quickstart for full setup instructions. That avoids maintaining the same procedure in two places.</p><p>The <code inline="">500</code> example is also unsupported by the current implementation. We should remove the invented <code inline="">message</code> field for now. Later, if we introduce a consistent application error handler, we can document its actual response.</p><h2>Confirmed Code Problems</h2><p>SQLite does not provide a native timezone-aware <code inline="">DATETIME</code> type in the same way that some production databases do. SQLAlchemy documents using a custom type to normalize values to UTC on storage and restore UTC information when loading them. (<a href="https://docs.sqlalchemy.org/en/21/dialects/sqlite.html?utm_source=chatgpt.com" title="SQLite">SQLAlchemy 2.1 Documentation</a>)</p><p>The suggested <code inline="">UTCDateTime</code> idea is sound, but we should implement the complete pattern, including both:</p><ul><li><p><code inline="">process_bind_param()</code> to normalize stored values</p></li><li><p><code inline="">process_result_value()</code> to restore UTC timezone information</p></li></ul><p>The <code inline="">site_code</code> issue is also real. The current length validator accepts spaces, and SQLite’s unique comparison treats uppercase and lowercase strings as different values. We should:</p><ol><li><p>trim surrounding whitespace</p></li><li><p>convert the code to uppercase</p></li><li><p>validate it against <code inline="">^[A-Z0-9-]+$</code></p></li><li><p>reject an empty result</p></li><li><p>add tests for spaces, lowercase normalization, and invalid characters</p></li><li><p>document the accepted format</p></li></ol><p>The test-gap feedback is accurate. The current suite does not test:</p><ul><li><p>a missing required field</p></li><li><p><code inline="">PATCH</code> for a nonexistent site</p></li><li><p><code inline="">DELETE</code> for a nonexistent site</p></li><li><p>invalid <code inline="">PATCH</code> data</p></li></ul><h2>Recommended Plan</h2><p>Create one stabilization pull request before continuing with solar panels:</p><pre><code class="language-text">fix/site-api-consistency</code></pre><p>That pull request should contain:</p><ol><li><p>README alignment</p></li><li><p>accurate 422 and 500 documentation</p></li><li><p>stable UTC timestamps</p></li><li><p>normalized and validated site codes</p></li><li><p>missing endpoint tests</p></li><li><p><code inline="">pyproject.toml</code> for plain <code inline="">pytest</code></p></li><li><p>a Python 3.12–3.14 CI matrix</p></li><li><p>a pinned Swagger UI version</p></li><li><p>environment-based database configuration</p></li><li><p>corresponding documentation updates</p></li></ol><p>This is not a setback. External review found exactly the type of mismatch that a documentation-focused engineer should catch and resolve.</p><p>Because <code inline="">feature/solar-panel-resource</code> is still empty, the clean next step is:</p><pre><code class="language-bash">git switch main
git branch -d feature/solar-panel-resource
git switch -c fix/site-api-consistency</code></pre><p>We should complete and merge that stabilization branch before recreating the solar-panel feature branch.</p></body></html>This is strong, mostly accurate feedback. I checked it against the merged repository. We should pause the solar-panel resource and harden the site milestone first.

```
## Assessment

| Item                           | Verdict                | Recommended response                                                   |
| ------------------------------ | ---------------------- | ---------------------------------------------------------------------- |
| 422 status text                | Partly correct         | Do not simply replace it without addressing Python-version differences |
| 500 example                    | Correct                | Remove `message` or implement a standard 500 handler                   |
| README                         | Correct                | Update or shorten it immediately                                       |
| Timestamp timezone             | Correct                | Add a robust UTC-aware SQLAlchemy type and tests                       |
| `site_code` validation         | Correct                | Normalize, validate, test, and document it                             |
| Test gaps                      | Correct                | Add the missing endpoint tests                                         |
| Plain `pytest` failure         | Reasonable improvement | Add `pyproject.toml`                                                   |
| Unpinned Swagger UI            | Correct                | Pin Swagger UI to a version                                            |
| Python 3.12 support            | Good recommendation    | Prove it through a CI matrix before documenting it                     |
| Environment-based database URI | Good recommendation    | Implement before deployment; we can include it in hardening            |
```

## Important Correction About 422

The feedback is correct for Python 3.12, but our documentation is not simply “wrong.”

Python 3.12 calls status `422` **Unprocessable Entity**. Python adopted the RFC 9110 name **Unprocessable Content** from Python 3.13 onward. Our project currently declares and tests against Python 3.14, which explains why we observed **Unprocessable Content**. ([[Python 3.14.7 documentation](https://docs.python.org/3/library/http.html?utm_source=chatgpt.com)][1])

If we support Python 3.12 or later, the JSON `status` text could differ across supported versions. A stable API should not expose version-dependent wording as part of its contract.

The best solution is to define a consistent error response ourselves and test it across the supported Python versions. Until then, clients should make decisions using the numeric `422` code, not its text label.

## Confirmed Documentation Problems

The [[README](https://github.com/ZainfoDevs/solar-site-monitoring-api/blob/main/README.md)](https://github.com/ZainfoDevs/solar-site-monitoring-api/blob/main/README.md) is stale in several places:

* the project-status note mentions only the health endpoint
* **Current Functionality** omits the site API
* **Planned Development** still lists features already implemented
* the test section mentions only the health test
* the setup procedure does not apply the database migration

I agree that the README should become a concise landing page and direct readers to the Quickstart for full setup instructions. That avoids maintaining the same procedure in two places.

The `500` example is also unsupported by the current implementation. We should remove the invented `message` field for now. Later, if we introduce a consistent application error handler, we can document its actual response.

## Confirmed Code Problems

SQLite does not provide a native timezone-aware `DATETIME` type in the same way that some production databases do. SQLAlchemy documents using a custom type to normalize values to UTC on storage and restore UTC information when loading them. ([[SQLAlchemy 2.1 Documentation](https://docs.sqlalchemy.org/en/21/dialects/sqlite.html?utm_source=chatgpt.com)][2])

The suggested `UTCDateTime` idea is sound, but we should implement the complete pattern, including both:

* `process_bind_param()` to normalize stored values
* `process_result_value()` to restore UTC timezone information

The `site_code` issue is also real. The current length validator accepts spaces, and SQLite’s unique comparison treats uppercase and lowercase strings as different values. We should:

1. trim surrounding whitespace
2. convert the code to uppercase
3. validate it against `^[A-Z0-9-]+$`
4. reject an empty result
5. add tests for spaces, lowercase normalization, and invalid characters
6. document the accepted format

The test-gap feedback is accurate. The current suite does not test:

* a missing required field
* `PATCH` for a nonexistent site
* `DELETE` for a nonexistent site
* invalid `PATCH` data

## Recommended Plan

Create one stabilization pull request before continuing with solar panels:

```text
fix/site-api-consistency
```

That pull request should contain:

1. README alignment
2. accurate 422 and 500 documentation
3. stable UTC timestamps
4. normalized and validated site codes
5. missing endpoint tests
6. `pyproject.toml` for plain `pytest`
7. a Python 3.12–3.14 CI matrix
8. a pinned Swagger UI version
9. environment-based database configuration
10. corresponding documentation updates

This is not a setback. External review found exactly the type of mismatch that a documentation-focused engineer should catch and resolve.

Because `feature/solar-panel-resource` is still empty, the clean next step is:

```bash
git switch main
git branch -d feature/solar-panel-resource
git switch -c fix/site-api-consistency
```

We should complete and merge that stabilization branch before recreating the solar-panel feature branch.

[1]: https://docs.python.org/3/library/http.html?utm_source=chatgpt.com "http — HTTP modules"
[2]: https://docs.sqlalchemy.org/en/21/dialects/sqlite.html?utm_source=chatgpt.com "SQLite"


***

## So, can we begin with this cleanup

Yes. We’ll complete the cleanup as a focused stabilization milestone before returning to the solar-panel resource.

Run:

```bash
git status
git switch main
git branch -d feature/solar-panel-resource
git pull --ff-only origin main
git switch -c fix/site-api-consistency
git status
```

This will:

1. confirm that the empty panel branch has no changes
2. return to `main`
3. safely delete the unused local panel branch
4. synchronize `main` with GitHub
5. create the cleanup branch
6. confirm the new working state

The expected final branch is:

```text
fix/site-api-consistency
```

Share the output before we make the first change. We’ll begin with the documentation mismatches because they affect portfolio credibility immediately.


***

Exactly. We’ll continue one change at a time so you can understand, implement, test, and document each decision yourself. The cleanup is not evidence that the project failed—it is a realistic engineering review cycle.

Once you share the branch-switching output, we’ll begin with the documentation inconsistencies, then move through the code and test improvements before returning to the solar-panel resource.

***

```
(.venv) zamathuli@FE-47-69-6E-B8-E8 solar-site-monitoring-api % git status
git switch main
git branch -d feature/solar-panel-resource
git pull --ff-only origin main
git switch -c fix/site-api-consistency
git status
On branch feature/solar-panel-resource
nothing to commit, working tree clean
Switched to branch 'main'
Your branch is up to date with 'origin/main'.
Deleted branch feature/solar-panel-resource (was eb316f0).
From https://github.com/ZainfoDevs/solar-site-monitoring-api
 * branch            main       -> FETCH_HEAD
Already up to date.
Switched to a new branch 'fix/site-api-consistency'
On branch fix/site-api-consistency
nothing to commit, working tree clean
(.venv) zamathuli@FE-47-69-6E-B8-E8 solar-site-monitoring-api % 
```

***

Perfect. The cleanup branch is ready:

* Current branch: `fix/site-api-consistency`
* Starting point: latest `main`
* Working tree: clean
* Solar-panel work remains untouched because its branch contained no changes

We’ll now address each review point separately and verify the current behaviour before editing anything.

## Step 1: Confirm the Actual 422 Response

Run this command from the project directory:

```bash
python - <<'PY'
from app import create_app
from app.extensions import db

app = create_app(
    {
        "TESTING": True,
        "SQLALCHEMY_DATABASE_URI": "sqlite:///:memory:",
    }
)

with app.app_context():
    db.create_all()

client = app.test_client()

response = client.post(
    "/sites",
    json={
        "site_code": "PTA-CBD-002",
        "name": "Pretoria Central East",
        "latitude": -100,
        "longitude": 28.2293,
    },
)

print("Status code:", response.status_code)
print("Response body:", response.get_json())
PY
```

This deliberately submits an invalid latitude. It uses an in-memory test database, so it will not change your development database.

Share the output here. We’ll use the evidence to decide whether the documentation needs correction or whether the wording depends on the Python version.

***

```
(.venv) zamathuli@FE-47-69-6E-B8-E8 solar-site-monitoring-api % python - <<'PY'
from app import create_app
from app.extensions import db

app = create_app(
    {
        "TESTING": True,
        "SQLALCHEMY_DATABASE_URI": "sqlite:///:memory:",
    }
)

with app.app_context():
    db.create_all()

client = app.test_client()

response = client.post(
    "/sites",
    json={
        "site_code": "PTA-CBD-002",
        "name": "Pretoria Central East",
        "latitude": -100,
        "longitude": 28.2293,
    },
)

print("Status code:", response.status_code)
print("Response body:", response.get_json())
PY
Status code: 422
Response body: {'code': 422, 'errors': {'json': {'latitude': ['Must be greater than or equal to -90 and less than or equal to 90.']}}, 'status': 'Unprocessable Entity'}
(.venv) zamathuli@FE-47-69-6E-B8-E8 solar-site-monitoring-api % 
````

***

The review feedback is correct for the application’s actual behaviour.

Your API returns:

```json
{
  "code": 422,
  "errors": {
    "json": {
      "latitude": [
        "Must be greater than or equal to -90 and less than or equal to 90."
      ]
    }
  },
  "status": "Unprocessable Entity"
}
```

Therefore, our documentation examples must use **Unprocessable Entity**, even though newer HTTP terminology also permits **Unprocessable Content**. Documentation should reflect what this API actually sends.

## Locate the Incorrect Wording

Run:

```bash
grep -Rni \
  --exclude-dir=.venv \
  --exclude-dir=.git \
  --exclude-dir=__pycache__ \
  "Unprocessable Content" .
```

This read-only command will show every file and line containing the incorrect wording. Share the output before changing anything.

***

```
(.venv) zamathuli@FE-47-69-6E-B8-E8 solar-site-monitoring-api % grep -Rni \
  --exclude-dir=.venv \
  --exclude-dir=.git \
  --exclude-dir=__pycache__ \
  "Unprocessable Content" .
./docs/guides/manage-sites.md:169:If the site does not exist, the API returns a `404 Not Found` response. If a supplied value fails validation, it returnsa `422 Unprocessable Content` response.
./docs/guides/manage-sites.md:207:- `422 Unprocessable Content` when the request data fails validation
./docs/reference/errors.md:77:## 422 Unprocessable Content
./docs/reference/errors.md:79:The API returns `422 Unprocessable Content` when the request contains data that fails validation.
./docs/reference/errors.md:108:  "status": "Unprocessable Content",
./docs/reference/errors.md:145:| `422 Unprocessable Content` | The submitted request data failed validation | Create and update operations |
(.venv) zamathuli@FE-47-69-6E-B8-E8 solar-site-monitoring-api % 
```

***

```
(.venv) zamathuli@FE-47-69-6E-B8-E8 solar-site-monitoring-api % perl -pi -e 's/Unprocessable Content/Unprocessable Entity/g' \
  docs/guides/manage-sites.md \
  docs/reference/errors.md
(.venv) zamathuli@FE-47-69-6E-B8-E8 solar-site-monitoring-api % perl -pi -e 's/Unprocessable Content/Unprocessable Entity/g' \
  docs/guides/manage-sites.md \
  docs/reference/errors.md
(.venv) zamathuli@FE-47-69-6E-B8-E8 solar-site-monitoring-api % 
```

***

The terminology is now correct. The verification revealed one spacing error on line 169:

```text
a`422
```

It should be:

```text
a `422
```

Fix it with:

```bash
perl -pi -e 's/a`422/a `422/' \
  docs/guides/manage-sites.md
```

Then inspect the relevant sections:

```bash
sed -n '160,175p' docs/guides/manage-sites.md
sed -n '70,115p' docs/reference/errors.md
```

This is exactly why we verify small automated replacements: the command corrected the requested wording, while the inspection exposed a nearby formatting issue that already existed.


***

```
zamathuli@FE-47-69-6E-B8-E8 solar-site-monitoring-api %  source /Users/zamathuli/Documents/GitHub/solar-site-monitoring-api/.venv/bin/activate
(.venv) zamathuli@FE-47-69-6E-B8-E8 solar-site-monitoring-api % perl -pi -e 's/a`422/a `422/' \
  docs/guides/manage-sites.md
(.venv) zamathuli@FE-47-69-6E-B8-E8 solar-site-monitoring-api % sed -n '160,175p' docs/guides/manage-sites.md
```

```
sed -n '70,115p' docs/reference/errors.md
```

You can update the following fields:

- `name`
- `latitude`
- `longitude`
- `status`

The API does not allow clients to change `id`, `site_code`, `created_at`, or `updated_at`.

If the site does not exist, the API returns a `404 Not Found` response. If a supplied value fails validation, it returns a `422 Unprocessable Entity` response.

## Delete a Site

> **Caution:** Deleting a site permanently removes its record from the current database.

```
Send a `DELETE` request with the site’s generated `id`:
  "status": "Conflict",
  "message": "A site with this site code already exists."
}
```

Changing the site name won't resolve the conflict because the API requires each `site_code` to be unique. Use a different operational site code or work with the existing site record.

## 422 Unprocessable Entity

The API returns `422 Unprocessable Entity` when the request contains data that fails validation.

This error can occur when a client:

- omits a required field
- submits an unsupported site status
- provides a latitude outside the range `-90` to `90`
- provides a longitude outside the range `-180` to `180`
- exceeds the allowed length of a text field

For example, the following request contains an invalid latitude:

```bash
curl -X POST \
  http://127.0.0.1:5000/sites \
  -H "Content-Type: application/json" \
  -d '{
    "site_code": "PTA-CBD-002",
    "name": "Pretoria Central East",
    "latitude": -100,
    "longitude": 28.2293
  }'
```

The API returns a response similar to:

```json
{
  "code": 422,
  "status": "Unprocessable Entity",
  "errors": {
    "json": {
      "latitude": [
        "Must be greater than or equal to -90 and less than or equal to 90."
      ]
    }
  }
(.venv) zamathuli@FE-47-69-6E-B8-E8 solar-site-monitoring-api % 
```

***
The `422` documentation now matches the API response, and the spacing is correct.

The first line shown from `errors.md` begins in the middle of the preceding `409` example only because `sed` started at line 70. It does not indicate a file problem.

## Step 2: Review the Documented 500 Response

Now locate and inspect the `500` example:

```bash
grep -n -A 25 -B 5 \
  "500 Internal Server Error" \
  docs/reference/errors.md
```

This read-only command displays the heading together with the surrounding explanation and response example. Share the output so we can correct only the inaccurate part.


***

## Before we continue, who defines the HTTP response? Are there standards whereby you cannot come up with your own

Yes—HTTP response status codes follow established standards. We should not invent our own status codes or change their meaning.

The Internet Engineering Task Force (IETF) publishes the HTTP standards. These standards define codes such as:

```
|  Code | Standard meaning                                                       |
| ----: | ---------------------------------------------------------------------- |
| `200` | Successful request                                                     |
| `201` | Resource created                                                       |
| `204` | Successful request with no response body                               |
| `404` | Requested resource not found                                           |
| `409` | Request conflicts with the current resource state                      |
| `422` | Request syntax is valid, but the submitted content cannot be processed |
| `500` | Unexpected server-side failure                                         |
```

There are three separate parts to understand:

1. **Status code**

   The numeric code has a standardized meaning. For invalid latitude data, `422` is appropriate because the API understands the JSON but rejects one of its values.

2. **Reason phrase or status text**

   Libraries may return `"Unprocessable Entity"` or the newer wording `"Unprocessable Content"` for `422`. The numeric code remains `422`, and clients should rely primarily on that number.

3. **Response body**

   The HTTP standard does not force every API to use exactly the same JSON body. We can design a consistent body such as:

```json
{
  "code": 422,
  "status": "Unprocessable Entity",
  "message": "The request body failed validation.",
  "errors": {
    "json": {
      "latitude": [
        "Must be greater than or equal to -90 and less than or equal to 90."
      ]
    }
  }
}
```

However, once we define that structure as our API contract, the implementation, OpenAPI specification, tests, and written documentation must all agree.

In this project:

* HTTP standards give us the meaning of `422`.
* Flask and Werkzeug currently supply `"Unprocessable Entity"`.
* Flask-Smorest creates the validation-error structure.
* Our schemas and endpoint decorators describe that structure in OpenAPI.
* Our documentation must show what the running API actually returns.

That is why we tested the endpoint before editing the guide. We used the API itself as evidence instead of choosing the wording based only on preference.


***
Good. The key distinction is:

> HTTP standards define the meaning of the status code, while the API defines the structure and wording of its response body.

Our responsibility is to ensure that the implementation, tests, OpenAPI specification, and written documentation describe the same behaviour.

Now inspect the `500` section:

```bash
grep -n -A 25 -B 5 \
  "500 Internal Server Error" \
  docs/reference/errors.md
```

Share the output, and we’ll compare that example with the API’s actual response.

***

This output shows only the summary-table entry. It does not include the inaccurate JSON example, which means the section probably uses a different heading.

Search for every reference to `500`, `Internal Server Error`, and the claimed message:

```bash
grep -nE \
  '500|Internal Server Error|unexpected error|unexpected problem' \
  docs/reference/errors.md
```

Then display the section around any earlier matching line. For example, if the output identifies line 120, we will inspect that area with:

```bash
sed -n '110,145p' docs/reference/errors.md
```

Run the first command and share its output before choosing the exact `sed` range.



***


zamathuli@FE-47-69-6E-B8-E8 solar-site-monitoring-api %  source /Users/zamathuli/Documents/GitHub/solar-site-monitoring-api/.venv/bin/activate
(.venv) zamathuli@FE-47-69-6E-B8-E8 solar-site-monitoring-api % python - <<'PY'
from app import create_app

app = create_app(
    {
        "TESTING": False,
        "PROPAGATE_EXCEPTIONS": False,
        "SQLALCHEMY_DATABASE_URI": "sqlite:///:memory:",
    }
)

@app.get("/diagnostic-error")
def diagnostic_error():
    raise RuntimeError("Diagnostic failure")

client = app.test_client()
response = client.get("/diagnostic-error")

print("Status code:", response.status_code)
print("Content type:", response.content_type)
print("Response body:", response.get_json(silent=True))
PY
[2026-10-01 15:32:14,220] ERROR in app: Exception on /diagnostic-error [GET]
Traceback (most recent call last):
  File "/Users/zamathuli/Documents/GitHub/solar-site-monitoring-api/.venv/lib/python3.14/site-packages/flask/app.py", line 1511, in wsgi_app
    response = self.full_dispatch_request()
  File "/Users/zamathuli/Documents/GitHub/solar-site-monitoring-api/.venv/lib/python3.14/site-packages/flask/app.py", line 919, in full_dispatch_request
    rv = self.handle_user_exception(e)
  File "/Users/zamathuli/Documents/GitHub/solar-site-monitoring-api/.venv/lib/python3.14/site-packages/flask/app.py", line 917, in full_dispatch_request
    rv = self.dispatch_request()
  File "/Users/zamathuli/Documents/GitHub/solar-site-monitoring-api/.venv/lib/python3.14/site-packages/flask/app.py", line 902, in dispatch_request
    return self.ensure_sync(self.view_functions[rule.endpoint])(**view_args)  # type: ignore[no-any-return]
           ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~^^^^^^^^^^^^^
  File "<stdin>", line 13, in diagnostic_error
RuntimeError: Diagnostic failure
Status code: 500
Content type: application/json
Response body: {'code': 500, 'status': 'Internal Server Error'}
(.venv) zamathuli@FE-47-69-6E-B8-E8 solar-site-monitoring-api % 

The diagnostic confirms the second review finding:

{
  "code": 500,
  "status": "Internal Server Error"
}

The logged stack trace is normal—it shows the simulated failure. Flask-Smorest converted that failure into a JSON response, but no application error handler added the documented message.

For this cleanup, we should make the documentation truthful by removing the invented field. We can consider a standardized error handler later as a separate design decision.

Run:

perl -0pi -e 's/"status": "Internal Server Error",\n  "message": "An unexpected error occurred\."/"status": "Internal Server Error"/' \
  docs/reference/errors.md

Then verify the updated section:

sed -n '120,140p' docs/reference/errors.md

The JSON example should now contain only code and status, matching the response we just observed.

zamathuli@FE-47-69-6E-B8-E8 solar-site-monitoring-api %  source /Users/zamathuli/Documents/GitHub/solar-site-monitoring-api/.venv/bin/activate
(.venv) zamathuli@FE-47-69-6E-B8-E8 solar-site-monitoring-api % perl -0pi -e 's/"status": "Internal Server Error",\n  "message": "An unexpected error occurred\."/"status": "Internal Server Error"/' \
  docs/reference/errors.md
(.venv) zamathuli@FE-47-69-6E-B8-E8 solar-site-monitoring-api % sed -n '120,140p' docs/reference/errors.md

## Default Error Response

Swagger UI displays a **Default error response** for each operation. This entry describes the general error structure used when an operation returns an error that is not documented with a specific status code.

default is not an HTTP status code. It acts as a fallback in the OpenAPI specification.

The API documents the expected 404, 409, and 422 responses separately where they apply. An unexpected error may use the default response structure:


json
{
  "code": 500,
  "status": "Internal Server Error"
}


Clients should use the numeric value in code and the HTTP response status to determine how to handle the failure.

## Error Summary

| Status | Meaning | Applies to |
(.venv) zamathuli@FE-47-69-6E-B8-E8 solar-site-monitoring-api % 


The 500 example now matches the response produced by the running application.

We have corrected two credibility issues using observed behaviour:

422 now uses the status text the API returns.
500 no longer promises a message field that the API does not provide.

Before moving to the README, confirm that these edits introduced no whitespace problems:

git diff --check

Then display the current README so we can identify outdated and duplicated information:

sed -n '1,240p' README.md

Share the output. We’ll revise the README as a concise project landing page and let the docs/ directory carry the detailed setup instructions.


***
```
grep -n "^## " README.md
sed -n '95,175p' README.md
```

The replacement is now complete and structurally correct:

* The duplicate setup sections are gone.
* `flask db upgrade` is included.
* The README directs readers to the detailed Quickstart and testing guide.
* All code fences are properly closed.
* The following sections render separately again.

## Update the Roadmap

The roadmap still presents completed capabilities as future work. Remove:

* mobile network base station site management
* request validation
* SQLAlchemy database models
* database migrations

Replace the complete **Planned Development** section with:

```markdown
## Planned Development

The project roadmap includes:

* solar-panel records linked to base station sites
* power-reading collection
* operational alerts
* JWT authentication and authorization
* additional test coverage as the API expands
* Docker support
* background tasks and email notifications
* deployment configuration

Each capability will be implemented, tested, and documented as the API develops.

***
```

This wording separates delivered functionality from planned work while reinforcing the project’s code-test-document workflow.

Save the README, then run:

```bash
git diff --check
git diff -- README.md docs/guides/manage-sites.md docs/reference/errors.md
```

Review the diff carefully and share it here. We want to confirm that this cleanup changed only the intended documentation.

`git diff --check` returned no output, so the edited files contain no whitespace errors.

The visible diff confirms that the opening and functionality sections changed as intended. The terminal displayed only the first part of the diff, so inspect the remaining changes with:

```bash
git diff -- \
  README.md \
  docs/guides/manage-sites.md \
  docs/reference/errors.md \
  | sed -n '45,240p'
```

This continues from the later part of the same diff and lets us confirm:

* the detailed README setup sections were replaced cleanly;
* the roadmap contains only future work;
* only the intended `422` terminology changed;
* the unsupported `500` message was removed.

Share that output before we move from documentation cleanup to the code and test improvements.

***

The diff is clean and accurate. The documentation now matches the current API:

* `422` examples use the status text returned by the application.
* The `500` example contains only fields the application returns.
* The README reflects the completed site milestone.
* The local setup includes the required database migration.
* Detailed procedures remain in the docs instead of being duplicated.
* The roadmap contains only future capabilities.

This forms a coherent documentation-only change, so we should preserve it as its own commit before changing application code.

## Stage the Documentation Cleanup

Run:

```bash
git add \
  README.md \
  docs/guides/manage-sites.md \
  docs/reference/errors.md
```

Then verify the staged content:

```bash
git diff --cached --check
git diff --cached --stat
git status
```

Share the output before committing. This keeps the Git history clear: one commit will document the accuracy cleanup, while later commits will cover validation, timestamps, configuration, and tests.


***

Everything is ready:

* Three intended documentation files are staged.
* `git diff --cached --check` found no whitespace errors.
* The larger deletion count is expected because we removed duplicated README procedures.
* No application code is included in this commit.

Commit the documentation cleanup:

```bash
git commit -m "Align documentation with current API behavior"
```

Share the output, and then we’ll begin the `site_code` validation improvement with a failing test first. That will demonstrate a practical test-driven workflow: describe the required behaviour in a test, observe the failure, and then implement the fix.


***

The documentation cleanup is now safely recorded in commit `d7e90b3`.

Next we’ll strengthen `site_code`. The intended rule will be:

* trim surrounding whitespace;
* convert letters to uppercase;
* allow only uppercase letters, numbers, and hyphens;
* reject blank values and other characters;
* preserve uniqueness after normalization.

Before writing a test, inspect the current site endpoint tests:

```bash
sed -n '1,260p' tests/test_sites.py
```

Share the output. We’ll add the first test in the correct location and discuss exactly what behaviour it expresses before running it.


***


