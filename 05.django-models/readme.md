# Djnago ORM (Object Relational Mapper)

**A Django Model is a Python class that defines the structure of a database table.**

- Create database tables.
- Store application data.
- Retrieve records from the database.
- Update existing records.
- Delete records.
- Define relationships between tables.
- Validate and manage database fields.

## Django Model Field Types

### Text Fields

- CharField: Name, username, city.
- TextField: Description, address, article.
- EmailField: Email addresses.
- SlugField: SEO-friendly URLs.

## Numeric Fields

- IntegerField: Age, quantity.
- DecimalField: Product prices, financial values.
- FloatField: Measurements and approximate decimal values.
- PositiveIntegerField: Non-negative quantities.

## Create and Apply Database Migrations

```py
python manage.py makemigrations

python manage.py migrate

python manage.py showmigrations

```

## Register Models in Django Admin

```py
python manage.py createsuperuser

```



