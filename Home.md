# django-models-extensions
## Contains extended fields for Django models

### VirtualFunctionField


Creates a virtual field that contains the calculated function for the fields of the current model

**queryset bulk_create for a model with this field - not supported yet!**


Attributes:

**output_field: Django model field**

**function: Django queryset function**


Example:
    
    from django.db import models
    from django.db.models import Value as V
    from django.db.models.functions import Now, Concat, Extract


    class Employees(models.Model):
    
        first_name = models.CharField(max_length=100)
        last_name = models.CharField(max_length=100)
        full_name = VirtualFunctionField(
            function=Concat(
                'first_name', V(' '), 'last_name'),
            output_field=models.CharField()
        )
        employment_date = models.DateField()
        experience_years = VirtualFunctionField(
            function=Extract(Now(), 'year') - Extract('employment_date', 'year'),
            output_field=models.IntegerField()
        )
    
        @classmethod
        def init(cls):
            data = [
                {'first_name': 'Anna',
                 'last_name': 'Ross',
                 'employment_date': '2010-01-01'},
                {'first_name': 'Allan',
                 'last_name': 'Butler',
                 'employment_date': '2013-10-03'},
                {'first_name': 'Barrett',
                 'last_name': 'Nash-Williams',
                 'employment_date': '2002-11-07'},
            ]
            cls.objects.filter().delete()
            for i in data:
                cls.objects.create(**i)