# Developer guide

django-object-preferences keeps a person's or a record's preferences in one JSON field on the record
itself. Any installed app declares a group of preferences as an ordinary Django form, and the
package gives a page to change them. It adds no table and no migration after the first.

## What it is for

A person's theme, language and page size, or how a project's or a dataset's pages behave: settings
like these belong to one record and are read far more often than they are changed. The package
stores them where the record already is, so reading one costs no extra query, and an app adds its
own group without touching a model.

It is not for values the server selects records by, for site-wide settings, or for a choice that
sits between two records. See "Scope & philosophy" in the
[README](https://github.com/django-mvp/django-object-preferences#scope--philosophy).

## Where to start

| To | Read |
|---|---|
| Set the package up and see a preferences page | [Getting started](getting-started.md) |
| Declare groups, read and change values, handle a changed declaration | [Usage in the README](https://github.com/django-mvp/django-object-preferences#usage) |
| Route the page, and decide who may use it | [The preferences page in the README](https://github.com/django-mvp/django-object-preferences#the-preferences-page) |
| Change what the page does when it saves | [Customise the preferences page](customise-the-page.md) |
| Use it in a project built with django-mvp | [Using it with django-mvp](django-mvp.md) |
| Look up a class, method, attribute or error | [Reference](../reference/index.md) |

