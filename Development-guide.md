The Cyclos 4 user interface is built with [Angular](https://angular.io/) and [Bootstrap](https://getbootstrap.com), using the [ngx-bootstrap](https://valor-software.com/ngx-bootstrap/) integration library.

We strive to follow the Angular best practices and [style guide](https://angular.io/guide/styleguide), except for the `app-` prefix on all component selectors. So, if you need to customize the application, like adding new custom functionality, implement some missing functionality, etc, it should be a straight forward process: fork the repository, add the Angular components / modules and declare them in the existing Angular modules.

The aspect we don't use from Angular is the application translation (i18n). Using the built-in solution has 2 drawbacks for us: the application is compiled for each translation (which would require systems using multiple translations to serve multiple copies of the application) and it would be harder to pick the correct language from the Cyclos configuration on runtime, as it would require us to assume a deployment scheme for the multiple languages. Instead, we use (https://github.com/cyclosproject/ng-translation-gen) to handle translations. It allows both a compile-time consistency check, as it generates a class that has all the translations, and to change the translation in runtime.

Below are several aspects of the application to take into account when developing additional functionality:

## Angular modules

The application has the following Angular modules so far:

* `AppModule`: The root application module. Declares the `AppComponent` class and imports the modules that are eagerly loaded on startup, and provides the application initializations;
* `AppRoutingModule`: Contains the route definitions for the basic pages, like home, login, registration and content page, as well as defines the lazy-loaded application modules;
* `CoreModule`: Contains the declarations of the components that define the application layout The root application module. Also provides all the shared services used on the application;
* `SharedModule`: Contains the declarations of the components, directives and pipes that are reused through the application. Also imports and re-exports the modules we use from other libraries;
* Modules with components imported directly by `AppModule`: These includes `LoginModule`, `HomeModule` and `ContentModule`;
* Modules loaded lazily: These includes `BankingModule`, `UsersModule` and `MarketplaceModule`.

All modules include the `SharedModule`, except for itself.
