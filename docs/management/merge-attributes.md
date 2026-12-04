# Merging attributes

`merge_attributes` is an RDMO management command for consolidating two domain attributes. It replaces every reference to a **source** attribute with a **target** attribute. Optionally, it also deletes the source attribute and rewrites references in view templates.

This is useful when an import or a modelling mistake has produced duplicate or obsolete attributes and existing questions, answers, conditions, tasks or views still point at the wrong one.

The command is available in RDMO 2.2.0 and later. Confirm it is present on your installation with:

```bash
python manage.py help merge_attributes
```

If your installation wraps `manage.py` under another name (for example `management.py`), use that script instead.

## The short version

```bash
# 1. Preview what would change (default: no writes)
python manage.py merge_attributes \
  --source https://example.org/terms/domain/project/old_field \
  --target https://example.org/terms/domain/project/new_field

# 2. Inspect every affected record
python manage.py merge_attributes \
  --source https://example.org/terms/domain/project/old_field \
  --target https://example.org/terms/domain/project/new_field \
  --verbosity 2

# 3. Apply the replacement
python manage.py merge_attributes \
  --source https://example.org/terms/domain/project/old_field \
  --target https://example.org/terms/domain/project/new_field \
  --save

# 4. Apply the replacement, update view templates, and delete the source
python manage.py merge_attributes \
  --source https://example.org/terms/domain/project/old_field \
  --target https://example.org/terms/domain/project/new_field \
  --save --view --delete
```

`--source` and `--target` are always required and take attribute **URIs**, not database IDs or paths. Quote them if your shell treats any character specially.

## What the command changes

The command discovers, at runtime, every model with a foreign key to `Attribute` (including models added by plugins) and reassigns all rows that point to the source. In a standard RDMO installation this means:

- **Questions** — `Question.attribute` now points to the target. The question will store new answers under the target attribute.
- **Values** — `Value.attribute` is reassigned for all projects. This includes values attached to snapshots, so historical snapshots are changed as well.
- **Conditions** — `Condition.source` now evaluates the target attribute.
- **Tasks** — `Task.start_attribute` and `Task.end_attribute` now use the target.
- **Views** — only when both `--save` and `--view` are given, and only exact quoted occurrences of the source URI (`'https://...'` or `"https://..."`) inside the template are replaced. Views are pre-selected by looking for the source attribute's path anywhere in the template, so review the reported views rather than assuming every one needed a change.

After moving the references, `--delete` removes the source attribute itself.

## What the command does not change

Merging is a reference replacement, not a deep merge:

- The target attribute's definition is left untouched. The source's comment, `locked` flag, editors and other metadata are not copied over.
- Values keep their own `text`, `option`, `file`, `unit`, `value_type` and external ID. Only their attribute reference changes.
- Questions, conditions and tasks keep their settings. A condition keeps its comparison value; a task keeps its offsets; a question keeps its value type, widget, unit and option sets.
- Child attributes are not reparented. In fact, a source attribute with descendants is rejected (see below).
- Hard-coded URIs in custom templates, theme files, export plugins, API clients, scripts or external documentation are not found or updated.
- Nothing is merged in the reverse direction: target references are never rewritten to the source.

## Rules and validation

Before changing anything, the command checks that:

1. Both URIs resolve to exactly one attribute. A missing URI or a URI shared by multiple attributes stops the command with an error.
2. Source and target are not the same attribute.
3. The source attribute has **no descendants** (no child attributes). Deleting a parent would affect its subtree, so this is refused. The target *may* have descendants, but for predictable value semantics the target should normally be a leaf attribute of the same kind.

These checks run even in preview mode, so a successful dry run tells you the merge is structurally possible.

## Things to keep in mind

### Always back up first

There is no undo, no confirmation prompt and no transaction wrapper. Once `--save` or `--delete` is used, the command executes immediately. If it fails partway through (for example on a database error), some records may already be changed. Take a database backup or test against a copy of the instance first.

### Dry runs are the default, and they are worth reading

Without `--save` and `--delete`, the command only lists:

- affected element counts per model,
- affected projects,
- affected views.

With `--verbosity 2`, it lists each affected record and its project. Check that the counts match your expectation before applying anything. In particular, verify that the **target question** is the semantically correct one.

### Never use `--delete` without `--save`

`--delete` runs independently of `--save`. If you delete the source without moving the references, the command warns:

```text
Source attribute ... was deleted without moving affected elements to the target attribute.
```

With the current models, the affected foreign keys use `SET_NULL`, so those questions, values, conditions and tasks are left without an attribute. Other models or plugins may use different delete behaviour or refuse the deletion. The safe form is always `--save --delete`, plus `--view` if view templates should be updated.

### Snapshot values change too

Values stored in project snapshots are reassigned along with current values. If snapshots are treated as immutable records of past exports, be aware that this command changes them. Re-check previously published or archived exports if that matters to your workflow.

### A merge can change meaning, not just naming

The command does not verify that source and target are semantically compatible. Before merging, compare the questions that use them: value type, unit, options, minimum/maximum, and whether one is a collection. Answers collected under the source will now appear under the target. If the target question expects a different value type or option set, existing answers may display incorrectly or fail value validation.

Conditions and tasks are affected in the same way: a condition may start evaluating a different answer, and a task may start or end on a different date.

### Views need explicit opt-in and a manual check

View templates are only modified by `--save --view`. The replacement is literal: it swaps quoted occurrences of the exact source URI. If a template refers to the attribute in another form, or the URI is split or built dynamically, it is not updated. After running with `--view`, inspect the reported views and render them once to confirm the output.

If any view still mentions the source and you delete it without `--view`, the template keeps pointing at an attribute that no longer exists. Either update those views first or leave the source attribute in place.

### Duplicate URIs block the command

RDMO attributes are looked up by URI. If several attributes share the same URI, the command aborts with a "returns multiple objects" error. Resolve the duplicate first; do not guess which one the command would pick.

### It can take time on large instances

The command loads and saves affected rows one at a time. On a large instance with many values, expect the run to take a while and consider a maintenance window. Do not interrupt it; because there is no transaction, an interrupted run can leave a partial merge.

## Recommended workflow

1. Note the exact source and target URIs.
2. Check the source attribute's children and the target question's value type, options and unit.
3. Back up the database (or restore a copy elsewhere).
4. Run the command without flags and review the counts and project list.
5. Run it again with `--verbosity 2` and review the individual records.
6. Apply with `--save`, adding `--view` if view templates must be updated.
7. Verify questions, conditions, tasks, values and views.
8. Run the dry run once more while the source still exists. It should report no affected elements. If a view is still listed, check whether it only mentions the source path as text rather than as a usable attribute reference.
9. Delete the source with `--delete`. Since no references remain, this run does not need `--save`; alternatively use `--save --delete` again, which is idempotent for the already-moved references.
