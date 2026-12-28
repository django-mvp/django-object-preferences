# Changelog

All notable changes to this project are documented here.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

<!--
  Everything not yet released goes under [Unreleased], grouped by change type:
  Added, Changed, Deprecated, Removed, Fixed, Security. Prepare Release promotes
  that section to a version heading and dates it.

  Do NOT write a version heading by hand. Tag Release fires on any push to main
  that touches pyproject.toml, and the only thing stopping it cutting a release
  from that push is the absence of a `## [X.Y.Z]` section matching the version
  in pyproject.toml. Writing one here defeats that guard, and the repository
  ends up with a tag and a GitHub Release for a version nobody prepared.

  Write for someone deciding whether to upgrade. Say what changed for them and
  what they have to do about it, not which files moved.
-->

## [Unreleased]

<!-- scriv-insert-here -->

## [v0.3.3] - 2026-12-28

### Changed

- CI no longer runs on draft pull requests, and a change that only touches documentation skips the test suite. The required checks keep their names and report as passed. A failing test run on `main` opens a "Tests failing on main" issue, and changes are recorded as files in `changelog.d/`.

- mvp-shared 0.8.0 is used for development tooling.

## [v0.3.2] - 2026-12-14

### Changed

- Development uses mvp-shared 0.7.

## [v0.3.1] - 2026-11-10

### Fixed

- A preference whose field cleans to a value JSON cannot encode can be saved.
  Such a value, like the `zoneinfo.ZoneInfo` that django-timezone-field's
  `TimeZoneFormField` gives, is stored as its text and cleaned again when read,
  so it still reads back as the type its field produces. Saving one used to
  raise `TypeError: Object of type ZoneInfo is not JSON serializable`. A value
  whose field does not clean its own text back to it still raises a
  `TypeError` on save, now naming the field and the value.

## [v0.3.0] - 2026-11-07

### Added

- A preference group can be given a `verbose_name`, the translatable name
  people see it called: `@register(User, name="locale",
  verbose_name=_("Language and region"))`, or the same argument to
  `registry.register()`. `PreferenceGroup.verbose_name` holds it, and is the
  group's name with a capital first letter when none is given, so existing
  groups read exactly as before.
- The preferences page heads each group with its `verbose_name`, and its
  template receives `groups`, each `PreferenceGroup` paired with its form, so a
  template of your own can do the same.

## [v0.2.0] - 2026-11-06

### Added

- `registry.get_preferences(record)` returns a record's preferences whatever
  its `PreferencesField` is called, so an app can read the preferences of a
  model it does not own without assuming the field's name.

## [v0.1.0] - 2026-10-15

### Added

- The package, generated and not yet doing anything.
- `PreferencesField`, the model field that turns preferences on for a model. A
  model carries it by adding the field and one migration, and a record stores
  an empty dictionary until a preference is changed. Reading the attribute
  returns a `RecordPreferences` for that record.
- The English message catalogue.
- Preference groups: a group is a Django form registered for a model with
  `register` or `registry.register()`, in a `preferences.py` module that the
  package finds in every installed app at startup. `registry.get_groups()`,
  `registry.get_group()` and `registry.get_field()` look groups and the model's
  field up. Startup stops with a clear error for a duplicate name, a model
  without `PreferencesField`, or a form with a model choice, file or
  multi-value field.
- Reading preferences: `record.preferences["group"]["name"]` returns the
  stored value as the field's type, or the field's default, with no database
  query.
- Changing preferences from code: `record.preferences.change("group", name=value)`
  validates the values with the group's form and keeps the group's other
  preferences, and `record.preferences.save()` writes only the preferences.
  `get_form()` and `apply()` do the same for a whole submitted form. A value
  changed back to its default is no longer stored, and a value the form
  rejects raises a `ValidationError` and leaves the record as it was.
- An example project in `example/`, with a command that seeds it, showing a
  group declared, read and changed.
- Changing a declaration is safe for records that already stored preferences.
  A stored value that no longer fits reads the default, a stored preference or
  group that is no longer declared is ignored, and saving a group clears its
  stale values.
- `PreferencesView`, a page where a person changes a record's preferences.
  Route it with `PreferencesView.as_view(model=...)`. It shows every group
  declared for the model, validates them all, and saves them together or not at
  all. Afterwards it sends the person back to the same page, or to
  `success_url`, and adds a success message when the messages framework is on.
  The package ships no URL and the page applies no access rule of its own. Its
  template, `object_preferences/preferences_form.html`, can be overridden.
