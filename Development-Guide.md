# Introduction

This document describes the development requirements for the application, such as code structure.

# PHP Dependencies/Packages

Any new PHP packages required to develop a feature will need to be reviewed for suitability. If you feel you need to add a dependency, you should request this in the issue you are working on. To avoid any time wastage, you may wish to wait for the request to be approved before beginning development with the dependency.

Where possible, you should try to resolve dependencies through the service container, to allow them to be easily replaced in the future if necessary. Most Laravel-specific packages will already do this in their service providers.

# Code Style

Code style is typically handled by StyleCI, with the below exceptions. See: [Contributing - Styling (StyleCI)](https://github.com/VATSIM-UK/core/wiki/Contributing#styling-styleci)

When attaching variables to a view, you should use `->with('name', $variable)`, instead of `->withName($variable)`.

When attaching multiple variables to a view, this should be done with an array, rather than multiple `->with()` calls, e.g.

```php
    return view('index')->with([
        'name1' => $var1,
        'name2 => $var2'
    ]);
```

Redirects in controllers should typically be in the form redirect()->route('route.name'), rather than redirect(route('route.name'));

# Code Structure

Where applicable, the constructors of controllers must use controller middleware to perform constructor logic, and dependencies should be injected. This prevents unnecessary or unexpected side effects. As constructors are also executed by some console commands, and in requests no middleware has been run yet when the controller constructor is executed, there MUST be no side effects in the main body of the constructor (but instead in controller middleware), e.g. there shouldn't be any DB calls in the main constructor.

All controllers must extend the appropriate (potentially abstract) class. This is simply correct inheritance management.

Where possible, controllers, services and other classes should inject or resolve all of their dependencies through the service container, such that they can be easily mocked. When unit testing a class, it should be possible to test in isolation, i.e. it should be possible for that class to never actually make a call to another class, but instead to a mock of that class.

Most types of classes (e.g. controllers, notifications, models etc.) should extend a base class within the application, which then in turn extends a framework class (if applicable).

Some methods in inherited classes can and should be refactored to traits ("concerns"). Methods in inherited classes should be methods genuinely for use by all child classes.

All middleware must be declared in the constructor of a controller, and not in the routes file. This will improve understanding of the code, and middleware management (i.e. if you look at a method, you can immediately identify what is protecting it). https://laravel.com/docs/5.5/controllers#controller-middleware 

All methods will be appropriately authorised by a $this->authorize() call, or a custom form request.

All views should be able to be created using view().

Model methods, either in the main model class, or its concerns, must be ordered as follows:
1. All properties defined at the top of the class.
2. Constructor
3. Notification routing (e.g. routeNotificationForSlack())
4. Relationships
5. Scopes
6. Accessors
7. Mutators
8. Other methods (e.g. isX, hasY, helper methods)
9. Magic methods

# Code Considerations

All routes will be cached. This means routes cannot use closures in the route file to define their logic.

All configuration will be cached. Therefore, all references to env() must be confined to the config files. Outside the config files, calls should be made to config() rather than env().

The application cache will be cleared on every deployment. The application should be robust, and understand this. The data in the cache may disappear at any time.

# Coding Practices and Patterns

In general, contributors should have a basic working knowledge of the following. This list is not exhaustive - this is simply a list of items one should definitely be, at the very least, aware of:
* Decorator pattern
* Domain-Driven Design (DDD) (in particular, repositories and services)
* *Facade pattern (note: not quite the same as Laravel facades)
* *Factory pattern
* Observer pattern
* Singleton pattern
* Strategy pattern

*Not typically used in our application, but useful to know the principles of.

All controllers must make use of services, and services must make use of repositories. This must be a full implementation, where repositories and services extend interfaces. For now, repositories may still return Eloquent models and collections, rather than generic models and collections. Using generic models is unnecessarily and will complicate what we are trying to achieve at this stage, and can be implemented later on.

Authorization should be implemented carefully. Sometimes, where appropriate, authorization will include guards against certain states (e.g. updating a model only if the model is in a specific state). Every situation is different, so the developer should keep good coding practises in mind when deciding where to place guards. If in a situation you think throwing a 403 wouldn't be an appropriate response, you've probably implemented something that shouldn't be an authorization.

Where plausible, any unused REST resource methods should be implemented and redirected to the next appropriate method. For example, if you use an edit method to also show the data to the user, the show method will redirect to the edit method.

All non-GET methods should typically perform authorisation (mostly admin routes) and validation (all routes) of the request.

Forms should all have associated models created, and new forms should have a new model passed to the view. This allows forms to determine the value that should go in a field using value="{{ old('property') ?: $model->property }}".

Accessors and mutators on models should be used for the correct reasons, and not in place of methods. Typically, accessors should modify the data in some way before returning it. They should not define new properties based on logic (e.g. to get the difference between int1 and int2, you should define a diff() method, rather than a diff property/accessor).

Generally, classes should make use of dependency injection (including Contracts) over facades, and facade usage should be minimal. Helper functions should also be preferred over facades. See https://laravel.com/docs/5.5/facades#when-to-use-facades 

Implicit route binding is preferred over explicit binding, and existing explicit route binding should be refactored.

Admin routes should generally make use of Route::resource() methods. This is typically not suitable for member routes, however they should still be used where appropriate.

The typical view structure of a resource route might look like:
* resource/
* * _form.blade.php
* * _table.blade.php
* * index.blade.php // includes table.blade.php
* * view.blade.php
* * create.blade.php // includes form.blade.php
* * update.blade.php // includes form.blade.php

The back() method should never be used for GET requests. Instead, an error should be shown, or the user redirected to a specific route (based on which is more HCI-appropriate).

Strings in classes, such as error messages or status messages, should typically be located in lang files and resolved.

Routes that provide listings should typically make use of pagination.
