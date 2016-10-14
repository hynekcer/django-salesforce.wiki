<sub>Blog page - exist here only, not on the main site</sub>

My frequent problem in development for Salesforce is: "How many existing fields should I add to the model? How much details about them? How to develop for a second company with very similar object structure and some simple specific fields? It is *nice* that a model can be exported by inspectdb, but how to document that some fields must be interpreted differently than by auto-detection?"

Python is pretty dynamic, the interactive Python command line is excellent, django-salesforce models are also useful for one-time data transformations, but what to do if I find in the middle of a long interactive session, that some field that my college yesterday added is not today in the Model? (Or he continuously improve his smart calculated field because he is a geek and he removed it and replaced by a similar better field?)

I see that most of simple fields in Django could be added, removed or modified dynamically in the data model. It is definitely not possible first for foreign keys and similar fields due to reverse relationship fields, the second for views and forms and admin due to obsoleted information remain there, and the last and most important reason are migrations. Django expects that the database must be altered according to a written model and also that an incomplete model would be unsafe due to possible data loss. Salesforce can work well with a subset of fields. Its data object attributes are more comprehensive that is necessary for a Django Field. Inheritance from abstract models with long fields are not the right way of composing a well readable model. A full introspection at run-time would be slow at startup and too blind and not documented.

I'm inclined to a combination of an handwritten model (especially useful for ForeignKeys and fields that should be mapped to nondefault names) a full automatically exported model (though the tables can be filtered by a regular expression `--table-filter=TABLE_NAME_FILTER` by inspectdb if django-salesforce is installed) and some simple rules how to combine both models.

Example for the current implementation:


*project/settings.py*

    INSTALLED_APPS = (..., 'my_app', 'inspect_models_app')

*inspect_models_app/models.py*

    # exported model
    class Contact(models.Model):
        # all fields ... automatically by inspectdb

*my_app/models.py*

    try:
        import inspect_models_app.models as models_template
    except ImportError:
        # this is useful for the case that the model is half rewritten by an
        # interrupted inspectdb, to can run inspectdb again
        models_template = None

    class Contact(models.Model):
        # some fields that you want to customize or to see in detail
        last_name = models.CharField(max_length=80)

        class Meta:
            db_table = 'Contact'
            # Example: explicit name case insensitive, two names by pattern, all custom
            # fields, but no name that starts by string 'deny'-
            dynamic_field_patterns = models_template, ['ShippingAddress',
                                                       'Last.*Id',
                                                       '-deny.*',
                                                       '.*__c']
``` python
```

I like this e.g. for exploration of data in an interactive session. I set much wider models that I expect to be necessary.

I expect that the current implementation can remain functional during the life of the project and it can be extended after a discussion if the principle proves. I'm inclined to filter column names this way by a list of case insensitive patterns that match from the beginning to the end of string (i.e. `'^(' + pattern + ')$'`) because an explicit list of names should work exactly and explicit wildcards are better readable than n obligatory symbols at the beginning/end ('^', '$'). Salesforce also compares the names case insensitive. It is possible that it will be extended later to be really dynamic at run-time or also a user defined function can be accepted to can filter also by field type etc. or it can be combined with the existing `multiple database support` to use a new app with the same basic model for every company or it all can be good enough: Many/all existing fields can be easily added by a regular expression. The "pattern model" can be easily refreshed for the current company by inspectdb before the start. Nice.

All details can be found in the long docs string of internal function `salesforce.models.make_dynamic_fields()`. Two demo examples can be found in `salesforce.testrunner.example.models.Organization` and `tests.inspectdb.dependent_model.models` (static combined example and one with pattern `'.*'` and a model regularly rewritten by `tests/inspectdb/test.sh`.

An advantage of the current solution is that it should work also with sqlite databases and application unit tests can run equally fast as now with sqlite. No migrations are necessary in tests with sqlite.

---

Notes:

It could be useful to set only the basic information for model fields. All read-only fields need not be set too in details. Many attributes are not important in the part of model that is frequently read, like `max_length`, `sf_readonly`, `default=models.DEFAULTED_ON_CREATE` etc. The can be more "dynamic" i.e. read from an external file.