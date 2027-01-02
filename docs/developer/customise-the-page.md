# Customise the preferences page

`PreferencesView` is an ordinary class-based view, so you change it by subclassing it. This page
covers the attributes and methods to override. The access rules are in
[the README](https://github.com/django-mvp/django-object-preferences#deciding-who-may-use-the-page).

## Send the person elsewhere after a save

Set `success_url`. Without one the person goes back to the same page:

```python
class ProjectPreferencesView(PreferencesView):
    model = Project
    success_url = "/projects/"
```

Override `get_success_url()` when the address depends on the record.

## Change the message

A success message is added at the `SUCCESS` level when Django's messages framework is installed.
Change its wording with `success_message`:

```python
from django.utils.translation import gettext_lazy as _


class ProjectPreferencesView(PreferencesView):
    model = Project
    success_message = _("Your project settings were saved.")
```

## Use your own template

The page is `object_preferences/preferences_form.html`, plain HTML with no styling. Put a template
of that name earlier on the template path, or set `template_name`. The template receives:

| Name | What it is |
|---|---|
| `record` | The record the page is for. |
| `forms` | Each group's form, by group name. |
| `groups` | A list of `(PreferenceGroup, form)` pairs, in registration order. |

Draw each form in its own `<fieldset>`, headed by the group's `verbose_name`, and include
`{% csrf_token %}`:

```html+django
<form method="post">
  {% csrf_token %}
  {% for group, form in groups %}
    <fieldset>
      <legend>{{ group.verbose_name }}</legend>
      {{ form }}
    </fieldset>
  {% endfor %}
  <button type="submit">Save</button>
</form>
```

Each form is prefixed with its group's name, so two groups can declare a preference of the same
name.

## Do something when preferences are saved

Override `forms_valid()`, which receives every group's valid form by name. Call `super()` to apply
the forms, save them once and redirect:

```python
class ProjectPreferencesView(PreferencesView):
    model = Project

    def forms_valid(self, forms):
        response = super().forms_valid(forms)
        notify_owner(self.object)
        return response
```

Override `forms_invalid()` to change how a rejected submission is shown. The page validates every
group before it decides, so `forms` holds all of them with all of their errors.

## Change which groups the page shows

`get_forms(data=None)` builds one form for each group declared for the model. Override it to leave a
group out:

```python
def get_forms(self, data=None):
    forms = super().get_forms(data)
    forms.pop("internal", None)
    return forms
```

A group left out here is also left out when saving, and its stored values stay as they were.
