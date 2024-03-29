Our SDD package is designed for easy integration into your Laravel project, aligning development practices with security best practices. Follow the steps below to implement SDD in your Laravel project.

### Requirements

- PHP ^7.4|^8.0 (or superior)
- Laravel ^9.0|^10.0|^11.0

### Install via Composer

To install the package, run the following command in your Laravel project's terminal:

```shell
composer require sdd/tests
```
This will install the `sdd/tests` package and all necessary files.

### Publishing Files
After installation, publish the essential security files using the Artisan command:

```shel
php artisan vendor:publish --provider="Sdd\SddServiceProvider" --tag=sdd-security
```
This will create the security directory structure and test files in your Laravel project.

### Package Structure
The SDD package includes a set of pre-configured services and tests:
- `app/Security/AuthenticationService.php:` Manages user authentication.
- `app/Security/AuthorizationService.php:` Handles authorization and access control.
- `app/Security/DataValidationService.php:` Provides data validation services.
- `tests/Security/*:` Contains tests for authentication, authorization, and data validation.



