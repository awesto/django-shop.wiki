# Refactor Documentation

Starting point for a better documentation structure. Proposal from @racitup:
It also really needs annotating with change history, especially settings (e.g. "Changed in v0.10.1").

## Architecture
1. Description of Django, CMS, admin, Angular, bootstrap, SASS, Haystack & DRF integration
2. Features
3. Exclusions/ ToDo list (link to reserved github issue number?)
4. Compatibility (python, django, CMS, DRF, etc..)

## Required component installation & what they're used for
1. python
2. node / npm
3. other (redis & elasticsearch?)

### Database integration
1. Migrations
2. Fixtures - items to include all CMS plugins & CMS shop pages (i.e. search, watch-list, cart, checkout, etc..)

### Minimum requirements
1. Settings
2. URLs
3a. Attaching CMS pages to Views
3b. Attaching DRF Views to URLs
4. Styling

## Customisation
1. Models & admin
2. Product Categories
3. Overriding Templates & Styling
4. Modifiers
5. Serializers
6. Search

Known external plugins (& degree of recommendation) e.g. Paypal, currencies, modifiers..
If you let me know where the best place to put it is, I may even be able to contribute a draft!

## List of topics not assigned to any chapter and in random order

* Organize your URLs
* Use django-CMS to create pages
* Register CMSApps: CatalogListApp, CatalogSearchApp, OrderApp
* Why do we deregister menu pool modifier
* How to internationalize URLs
* How to reset the password (why can't this be done like we handle views)
* How to implement self-registration of users
* FAQs
* The Shop uses DRF Views exclusive, there are no Django Views
* How to create a Catalog List View without the CMS
* How to create a Catalog Search View without the CMS
* How to create the Order Views without the CMS
* How to pass additional parameters to the View inside the ``url()`` call
* Access pages expecting HTML or JSON
* Routing to the shop's endpoints
* the role of AngularJS
* initializing AngularJS components using Sekizai
* How deferred models work
* Merchant is responsible for creating migrations
* Why is the deferred model superior to EAV
* Why is the BaseProduct model almost empty (no field for price, product code, etc.)
* When to use and how to handle polymorphism
* what is the smallest common denominator for all products, to show in product list views 
* Put business logic into serializers
* Handle model translations with django-parler
* How to extend the AddToCartSerializer for variations
* How to handle items in stock using AddToCartSerializer
* How to contribute and report bugs
* PEP8 and additional style guide
* 