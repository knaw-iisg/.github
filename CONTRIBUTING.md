# Contributing to the IISG knowledge graph pipelines

The repositories in this organisation turn IISG's catalogues, archives and other
sources into the RDF of the IISG knowledge graph. This guide covers how we
report and fix problems in that RDF. It applies to every repository here unless
a repository has its own `CONTRIBUTING.md`.

## In short

1. **Issue first.** Describe the problem with an example record.
2. **Branch and fix.** Put `Closes #<issue>` in the pull request.
3. **Show the effect.** Give the command to run the example record before and after the change, and the difference in the output.
4. **Add a regression test**, so the problem can't come back unnoticed.
5. **Look for leftovers.** If you renamed something, search for the old name.
6. **Review, merge, release.**

## 1. Report the problem in an issue

Open an issue in the repository that produces the wrong output, even when you
already have a fix. The issue records *what* is wrong and *why*. The pull
request records *how* it was fixed.

A good report gives:

- **What is wrong:** the property or value as it is now, and what it should be.
- **Why:** a link to the source that says so, such as the
  [schema.org](https://schema.org/) definition, the NDE application profile or
  the MARC specification.
- **An example record:** its ID or IRI and a link to the record in the
  catalogue, so anyone can check it.
- **How to reproduce it:** the command that shows the problem for that record.
  Each repository's README gives its command. For biblio-etl, for example:

  ```bash
  python -m biblio_etl.cli --source oai --record-id 1100503
  ```

- **Scope, if you know it:** how many records are affected.

### Is it the code or the data?

Some problems come from the source data, not the pipeline: a typo in a
catalogue record, or a value no rule can read reliably. Don't work around these
in code. Report them in an issue that lists the records for the catalogue team
to check. The next harvest picks up the corrected records without a code change.

## 2. Fix it on a branch

- Branch off an up-to-date `main` and give the branch a short, descriptive
  name in kebab-case, e.g. `fix-year-range-dates`.
- Keep the pull request about one problem.
- Put `Closes #<issue>` in the pull request description (or in a commit
  message). GitHub then closes the issue when the pull request is merged.
- If the change affects a documented mapping (e.g. `marc-to-sdo-mapping.md`),
  update the documentation in the same pull request.

## 3. Show the effect on real data

Run the example record from the issue on `main` and on your branch, and show
the difference in the pull request:

```diff
-    sdo:recordedIn event:459726 ;
+    sdo:recordedAt event:459726 ;
```

This lets the reviewer see what the change does without reading the code. The
output should differ only where you meant it to.

A live record can change between your two runs, for example when someone edits
it in the catalogue. For a comparison that can't be disturbed that way, save the
record as a *fixture* (a copy of the record in a file in the repository) and run
both versions on that copy instead.[^fixture] The same fixture can then serve as
the input for the regression test in step 4.

## 4. Add a regression test

The before/after run proves the fix once. A test in `tests/` keeps proving it
every time the test suite runs, so a later change can't silently undo it.

- **Use input that doesn't change.** Write a small, hand-made piece of input
  inside the test, or use a saved copy of a record (a *fixture*), e.g. in
  `static/biblio/sourceData/`. Don't fetch the record live: if the catalogue
  record or the server changes, the test fails for reasons that have nothing to
  do with the code.
- **Test the fix itself.** Check that the right output is there, and, where it
  matters, that the wrong output is gone.
- **Check that the test catches the bug.** It should fail on `main` and pass
  on your branch.
- **Run the full test suite** before you ask for review.

## 5. Look for leftovers

When you rename a property, class or value, search the whole repository for the
old name:

```bash
grep -rn "recordedIn" .
```

Check every hit: code, comments, docstrings, tests and documentation.

## 6. Describe, review and merge

A pull request description has four parts:

- **Problem:** what was wrong, with numbers if you have them.
- **Change:** what you changed, per file if that helps.
- **Impact:** what changes in the knowledge graph after the next run.
- **Test plan:** a checklist of what you ran: the before/after run, the new
  test, the full suite.

Ideally, someone other than the author reviews and merges.

### From merge to knowledge graph

The IISG knowledge graph at LDMAX is built from four pipelines: archive-etl,
authorities-etl, dataverse-etl and biblio-etl. Airflow runs each one on a
schedule, from that pipeline's container image.

A merge to `main` doesn't change that image. To get a fix into the graph:

1. Merge the pull request into `main`.
2. Push a version tag, e.g. `v0.2.0`. Check the existing tags first and pick
   the next number.
3. The tag starts the release workflow. It builds and tests the image, then
   moves the image's `latest` tag to it.
4. Airflow uses `latest` on the pipeline's next scheduled run, and the fix is
   in the graph after that run.

[^fixture]: **Saving a record as a fixture.** Fixtures are the JSON files in
    each repository's `static/<source>/sourceData/` folder. In biblio-etl, this
    saves record 1100503 there:

    ```bash
    python -c "
    import json
    from biblio_etl.harvest import harvest_records
    record = next(harvest_records(identifier='oai:socialhistoryservices.org:1100503'))
    with open('static/biblio/sourceData/collections1100503.json', 'w', encoding='utf-8') as f:
        json.dump(record, f, ensure_ascii=False, indent=2)
    "
    ```

    Then run it from the fixture instead of the live source, on `main` and on
    your branch:

    ```bash
    python -m biblio_etl.cli --source fixtures --record-id 1100503
    ```

    Commit the fixture together with your change. `--source fixtures` also
    exists in archive-etl and authorities-etl; see each repository's README.
