**as_dict** - Convert queryset to dict or defaultdict(list) with 'key', as dict key,
and 'values' as array dict values or dict

Params:
  :key:
    <string> dictionary key
  :values:
    <iterable> iterator with values for the key-value pair
  :unique_key:
    <bool> if True, return dict. If False - return defaultdict(list)
  :expressions:
    like kwarg data. Other field for the key-value pair
  :return:
    <dict> or <defaultdict(list)>


.. code:: python

  Emp.objects.filter().as_dict(key='job')
  defaultdict(<class 'list'>, {
    ...
    'CLERK': [
      {'id': 170, 'empno': Decimal('7369'), 'ename': 'SMITH'},
      {'id': 180, 'empno': Decimal('7876'), 'ename': 'ADAMS'},
      {'id': 181, 'empno': Decimal('7900'), 'ename': 'JAMES'},
      {'id': 183, 'empno': Decimal('7934'), 'ename': 'MILLER'}],
    'SALESMAN': [
      {'id': 171, 'empno': Decimal('7499'), 'ename': 'ALLEN'},
      {'id': 172, 'empno': Decimal('7521'), 'ename': 'WARD'},
      {'id': 174, 'empno': Decimal('7654'), 'ename': 'MARTIN'},
      {'id': 179, 'empno': Decimal('7844'), 'ename': 'TURNER'}],
    ...
  })

  Emp.objects.filter().as_dict(key='empno', unique_key=True)
  {
    ...
    Decimal('7369'): {'id': 170, 'job': 'CLERK', 'ename': 'SMIH'},
    Decimal('7499'): {'id': 171, 'job': 'SALESMAN', 'ename': 'ALLEN'},
    Decimal('7521'): {'id': 172, 'job': 'SALESMAN', 'ename': 'WARD'},
    Decimal('7566'): {'id': 173, 'job': 'MANAGER', 'ename': 'JONES'},
    ...
  }

  Emp.objects.filter().as_dict(key='empno', values=['ename', ], unique_key=True)
  {
    ...
    Decimal('7369'): {'ename': 'SMITH'},
    Decimal('7499'): {'ename': 'ALLEN'},
    Decimal('7521'): {'ename': 'WARD'},
    Decimal('7566'): {'ename': 'JONES'},
    ...
  }


**as_df** - Return pandas dataFrame with columns in \*fields

Params:
  :\*fields:
    <string> columns names as queryset field
  :expressions:
    like kwarg data. Other field for DataFrame columns
  :return:
    <DataFrame object>


.. code:: python

  Emp.objects.filter().as_df('job', 'ename')


models.py
-------------------

.. code:: python

  from django.db import models
  from django_models_extensions.models.base import QuerysetExtension

  class EmpQuerySet(QuerysetExtension):
      pass


  class Emp(models.Model):
      empno = models.DecimalField(
          db_column='empno',
          max_digits=4,
          decimal_places=0,
          null=False,
      )
      ename = models.CharField(
          db_column='ename',
          max_length=10,
          default=None,
          null=True,
      )
      job = models.CharField(
          db_column='job',
          max_length=9,
          default=None,
          null=True,
      )

    objects = EmpQuerySet.as_manager()