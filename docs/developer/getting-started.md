# Getting started

This page takes a project from install to a working preferences page for one model. It uses a
`Project` model. The README covers each step in more depth.

## Install

```bash
pip install django-object-preferences
```

```python
INSTALLED_APPS = [
    # ...
    "object_preferences",
]
```

The package needs Django 5.2 or later and Python 3.12 or later. It has no settings.

## Add the field

Add a `PreferencesField` to the model whose records carry preferences, then make and run the
migration:

```python
from django.db import models

from object_preferences.fields import PreferencesField


class Project(models.Model):
    name = models.CharField(max_length=100)
    preferences = PreferencesField()
```

```bash
python manage.py makemigrations
python manage.py migrate
```

A model has exactly one `PreferencesField`. This is the only migration the package asks of your
project: declaring preferences later adds no table and no migration.

## Declare a group

Create `preferences.py` in any installed app. The package imports that module from every installed
app when Django starts. Register a form for the model, and give every field an `initial`, which is
the value a record has until someone changes it:

```python
# projects/preferences.py
from django import forms

from object_preferences.registry import register

from .models import Project


@register(Project, name="display")
class DisplayPreferences(forms.Form):
    theme = forms.ChoiceField(
        choices=[("light", "Light"), ("dark", "Dark")], initial="light"
    )
    page_size = forms.IntegerField(initial=25, min_value=5, max_value=100)
```

## Read and change a value

```python
project = Project.objects.create(name="Atlas")
project.preferences["display"]["theme"]   # "light"

project.preferences.change("display", theme="dark")
project.preferences.save()
project.preferences["display"]["theme"]   # "dark"
```

`change` checks the values with the group's form, and `save` writes only the preferences. Reading
never queries the database.

## Route the page

`PreferencesView` is a Django `DetailView`. Route it with the model, and decide who may use it
before you do: the page applies no access rule of its own.

```python
# urls.py
from django.contrib.auth.mixins import PermissionRequiredMixin
from django.urls import path

from object_preferences.views import PreferencesView
from projects.models import Project


class ProjectPreferencesView(PermissionRequiredMixin, PreferencesView):
    model = Project
    permission_required = "projects.change_project"


urlpatterns = [
    path(
        "projects/<int:pk>/preferences/",
        ProjectPreferencesView.as_view(),
        name="project-preferences",
    ),
]
```

Open `/projects/1/preferences/`. The page shows the `display` group as a fieldset with a Save
button. An invalid value anywhere saves nothing and shows every error at once.

## Next

- [Customise the preferences page](customise-the-page.md)
- [Using it with django-mvp](django-mvp.md)
- [Reference](../reference/index.md)
