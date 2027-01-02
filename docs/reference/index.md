# Reference

Every name below is importable from the module shown. The package has no Django settings, no URLs
and no models of its own.

## `object_preferences.fields`

### `PreferencesField`

A `JSONField` that holds the values a record has changed from their defaults, as a dictionary of
groups. A model has exactly one.

| Default | Value |
|---|---|
| `default` | `dict` |
| `blank` | `True` |
| `editable` | `False`, so a `ModelForm` leaves it out |
| `encoder` | `DjangoJSONEncoder` |

It takes `JSONField`'s arguments, and any you give replace these defaults. Its migration reads
`PreferencesField()` while each default is unchanged.

### `PreferencesDescriptor`

Installed on the model by the field. Reading the attribute returns a `RecordPreferences` for the
record. Assigning a dictionary, or another record's `RecordPreferences`, stores the dictionary.

### `RecordPreferences`

One record's preferences: a read-only `Mapping` of group name to a read-only mapping of that group's
values. Iterating it gives the group names declared for the record's model.

| Member | What it does |
|---|---|
| `record` | The record the preferences belong to. |
| `field` | The `PreferencesField` that stores them. |
| `stored` | The dictionary the record stores. It holds only changed values. |
| `preferences[group]` | The group's values, stored or default. `KeyError` for a group that is not declared. |
| `get_form(name, data=None, **kwargs)` | The group's form, starting from the record's current values and bound to `data` when given. Other keyword arguments, such as `prefix`, go to the form. |
| `change(name, **values)` | Validates the values with the group's form and sets them in memory. `ValidationError` for an invalid value, `KeyError` for an undeclared group or preference. |
| `apply(name, form)` | Stores a valid bound form's values, replacing the group's stored values. `TypeError` for a form that is not the group's, `ValueError` for an unbound one, `ValidationError` for an invalid one. |
| `save()` | Writes only the preferences, with `update_fields`. `ValueError` for a record with no primary key, `DatabaseError` for one with no row. |

See "Reading preferences" and "Changing preferences from code" in the
[README](https://github.com/django-mvp/django-object-preferences#reading-preferences) for how
defaults and changed declarations read.

## `object_preferences.registry`

### `register(model, *, name, verbose_name="")`

A decorator that registers a form as a group on the project-wide registry and returns the form
unchanged.

### `registry`

The project-wide `PreferenceRegistry`.

| Method | What it does |
|---|---|
| `register(model, name, form_class, verbose_name="")` | Declares a group and returns its `PreferenceGroup`. `ImproperlyConfigured` when the model has no single preferences field, the name is taken, or the form has a `ModelChoiceField`, `FileField` or `MultiValueField`, or a subclass of one. |
| `get_groups(model)` | The model's groups, in registration order. Parents and proxies are not included. |
| `get_group(model, name)` | One group. `KeyError` naming it when it is not declared. |
| `get_field(model)` | The model's `PreferencesField`. `ImproperlyConfigured` unless it has exactly one. |
| `get_preferences(record)` | The record's `RecordPreferences`, whatever its field is called. |
| `declarations` | Each model's groups by name. |

### `PreferenceGroup`

A frozen dataclass returned by `register`.

| Attribute | What it is |
|---|---|
| `model` | The model whose records carry the group. |
| `name` | The group's name, unique for the model. Its key in `record.preferences`. |
| `form_class` | The form whose fields are the preferences. |
| `verbose_name` | What people see the group called. The name with a capital first letter when not given. |

It also has `defaults()`, `read()`, `encode()` and `to_stored()`, which `RecordPreferences` uses to
read and store values. A project rarely calls them.

## `object_preferences.views`

### `PreferencesView`

A `DetailView` that shows every group declared for the record's model as a fieldset, and saves them
all or none. Route it with `as_view(model=...)`. It applies no access rule.

| Attribute | Default | What it does |
|---|---|---|
| `template_name` | `object_preferences/preferences_form.html` | The page's template. |
| `context_object_name` | `record` | The record's name in the template. |
| `success_url` | `None` | Where to go after a save. The same page when `None`. |
| `success_message` | "The preferences were saved." | Added at the `SUCCESS` level when the messages framework is installed. |

| Method | What it does |
|---|---|
| `get_preferences()` | The record's `RecordPreferences`. |
| `get_forms(data=None)` | Each group's form by name, prefixed with the group's name. |
| `post()` | Validates every form, then calls `forms_valid` or `forms_invalid`. |
| `forms_valid(forms)` | Applies each form, saves once, adds the message and redirects. |
| `forms_invalid(forms)` | Renders the page again with the forms and their errors. |
| `get_success_url()` | `success_url`, or the page's own path. |

The template receives `record`, `forms` and `groups`. See
[Customise the preferences page](../developer/customise-the-page.md).

## `object_preferences.apps`

`ObjectPreferencesConfig` has the label `object_preferences`. When Django starts, its `ready()`
imports the `preferences` module of every installed app, which registers the groups declared there.

## Errors

| Error | Raised when |
|---|---|
| `ImproperlyConfigured` | At startup, for a group that cannot be registered. When a view or `registry.get_preferences` is given a model with no single `PreferencesField`. |
| `KeyError` | A group or preference that was never declared is read or changed. |
| `ValidationError` | A value is rejected by the group's form. `error_dict` is keyed by field name, and a form-level error is under `NON_FIELD_ERRORS`. |
| `TypeError` | A preference's value can be stored neither as JSON nor as its text. |

## Translations

The package marks its strings for translation: the app's name, the field's `verbose_name` and
`help_text`, the success message and the default template's text. It ships only the English
catalogue, so a project that wants another language provides the translations.
