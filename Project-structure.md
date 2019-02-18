The project is comprised of the following root folders:

- `src`: The main Angular source folder, root of the `TypeScript` compiler;
  - `app`: The main application source folder. Contains a folder per module;
    - `api`: Generated folder containing the output of the [ng-openapi-gen](https://github.com/cyclosproject/ng-openapi-gen) execution. This folder is excluded from git, as it is generated;
    - `banking`: Components, module and routing for the banking module;
    - `content`: Components for presenting customized content;
    - `core`: The core module, containing all shared services and the components used on the top-level application layout;
    - `home`: The home module, containing the components presented on the home and dashboard pages;
    - `login`: The login module, containing the login page, as well as other related features, such as the forgot password, changing an expired login password and accept pending agreements before using the application;
    - `marketplace`: The marketplace module, containing functionality related to advertisements;
    - `messages`: Generated folder, containing the output of the [ng-translation-gen](https://github.com/cyclosproject/ng-translation-gen) execution. This folder is excluded from git, as it is generated;
    - `shared`: The shared module, containing all components, directives and pipes which are reused on the application;
    - `users`: The users module, containing functionality related to user search, view / edit profile, registration and contacts.
  - `content`: Contains some static content pages used in the examples provided for the guests home page and a dashboard item showing a fake event list;
  - `environments`: Contains the main `configuration.ts` file, in which crucial aspects of the application are configured;
  - `icons`: Contains SVG files which are used as icons. Their content is inlined in the final application;
  - `images`: Contains images used on the application, and, important, the `logo.png` file which is included in the top bar;
  - `locale`: Contains the JSON files used to translate the application;
  - `openapi`: Contains the Cyclos API descriptor file in the OpenAPI 3 format.