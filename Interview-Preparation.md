<h3 data-section-id="1rskdr6" dir="auto" data-start="162" data-end="184" class="PDq2pG_selectionAnchorContainer">What we have built<span aria-hidden="true" class="PDq2pG_selectionAnchor"></span></h3>
<ul data-start="186" data-end="617">
<li data-section-id="1v6lp3t" data-start="186" data-end="259">
<code data-start="188" data-end="204">app/schemas.py</code> defines the API’s expected input and output structure.
</li>
<li data-section-id="9hsr6t" data-start="260" data-end="323">
<code data-start="262" data-end="277">app/models.py</code> defines how a site is stored in the database.
</li>
<li data-section-id="ris5gm" data-start="324" data-end="396">
<code data-start="326" data-end="345">app/extensions.py</code> creates the shared database and migration objects.
</li>
<li data-section-id="19vfq0t" data-start="397" data-end="458">
<code data-start="399" data-end="416">app/__init__.py</code> configures and initializes those objects.
</li>
<li data-section-id="gwm57w" data-start="459" data-end="531">
Importing <code data-start="471" data-end="477">Site</code> registers the <code data-start="492" data-end="499">sites</code> table in SQLAlchemy’s metadata.
</li>
<li data-section-id="1oiz8u4" data-start="532" data-end="617">
The test file verifies that the schema accepts valid data and rejects invalid data.
</li>
</ul>
<p dir="auto" data-start="619" data-end="672">The schema and model have related but different jobs:</p>
<div dir="auto" class="group TyagGW_tableContainer"><div tabindex="-1" class="TyagGW_tableWrapper flex flex-col-reverse w-fit">
Layer | Responsibility
-- | --
Marshmallow schema | Validates and serializes API data
SQLAlchemy model | Represents and stores database records
Database constraint | Protects data integrity at the database level

</div></div>
<p dir="auto" data-start="905" data-end="977">Before we proceed, explain these three points briefly in your own words:</p>
<ol data-start="979" data-end="1212">
<li data-section-id="18jsb55" data-start="979" data-end="1042">
Why do we need both <code data-start="1002" data-end="1020">SiteCreateSchema</code> and the <code data-start="1029" data-end="1035">Site</code> model?
</li>
<li data-section-id="66xk19" data-start="1043" data-end="1126">
Why do we validate latitude in the schema and also constrain it in the database?
</li>
<li data-section-id="au2btg" data-start="1127" data-end="1212">
Why did we import <code data-start="1148" data-end="1154">Site</code> in <code data-start="1158" data-end="1175">app/__init__.py</code> even though we do not call it there?
</li>
</ol>
<p dir="auto" data-start="1214" data-end="1339" data-is-last-node="" data-is-only-node="">Your explanation does not need to use formal wording. The goal is to confirm the ideas in language that feels natural to you.</p>




A strong explanation would be:

The schema defines the data that the API accepts and returns. It checks incoming values before the application processes them and converts Python objects into response data.

The Site model defines how a telecommunications site maps to a database table, including its columns and constraints. Importing the model registers the table definition in SQLAlchemy’s metadata.

The application factory in app/__init__.py creates the Flask application, loads its configuration, and connects the API, database, and migration extensions to it.

One important distinction: the model has registered the table definition, but we have not created the physical database table yet. The output: