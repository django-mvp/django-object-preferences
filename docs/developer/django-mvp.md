# Using it with django-mvp

django-object-preferences does not depend on django-mvp and works in any Django project. django-mvp
depends on it: django-mvp stores each person's preferences on the user model with this package and
shows them on its Account Center's preferences page. This page covers what that means for a project
built with django-mvp. django-mvp's own
[preferences guide](https://github.com/django-mvp/django-mvp/blob/main/docs/developer/preferences.md)
is the place for the details on its side.

## What a project built with django-mvp sets up

- `object_preferences` in `INSTALLED_APPS`.
- A user model with a `PreferencesField`, either through django-mvp's `mvp.models.PreferencesMixin`
  or as a field of your own under any name. A project whose user model already has an attribute
  called `preferences` names the field something else.
- `mvp.middleware.PreferencesMiddleware` in `MIDDLEWARE`, below `AuthenticationMiddleware`.

django-mvp stops the project at startup, naming what to add, when the user model has no
`PreferencesField`.

## Add a group to the Account Center

Declare a group for the user model in a `preferences.py` module of any installed app, as
[Getting started](getting-started.md) shows for a `Project`:

```python
# yourapp/preferences.py
from django import forms
from django.contrib.auth import get_user_model
from django.utils.translation import gettext_lazy as _
from object_preferences.registry import register


@register(get_user_model(), name="reminders", verbose_name=_("Reminders"))
class ReminderPreferences(forms.Form):
    digest = forms.ChoiceField(
        choices=[("daily", "Daily"), ("weekly", "Weekly")], initial="weekly"
    )
```

The group appears on django-mvp's preferences page as a fieldset of its own beside the others, and
one Save button saves every group together. You write no view, URL or template for it.

## Read a person's values

Read through the registry, not through the attribute name, because the field's name is the
project's choice:

```python
from object_preferences.registry import registry

registry.get_preferences(person)["reminders"]["digest"]
```

## What each side owns

| django-object-preferences | django-mvp |
|---|---|
| The field, the registry, validation and storage | The user model mixin and the middleware |
| The unstyled page, `PreferencesView`, for any model | The styled preferences page for the signed-in person |
| No groups of its own | A timezone and language group |
