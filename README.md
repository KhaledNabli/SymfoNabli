# SymfoNabli

Historical Symfony 2.5 development platform that explored authentication, content, recommendation, event-stream, channel-connector, and SAS Event Stream Processing management features.

## Technology snapshot

- PHP 5.3.3+
- Symfony 2.5
- Doctrine ORM
- Twig
- Bootstrap 3 and jQuery 1.x
- FOSUserBundle, OAuth, Sonata Admin, and custom application bundles

## Historical setup

The original Symfony workflow was based on Composer:

```bash
composer install
php app/console server:run
```

Installation requires environment-specific parameters and old package versions that may no longer resolve on a modern PHP runtime.

## Security warning

Symfony 2.5 and the bundled dependencies are unsupported. Do not deploy this repository. Any revival should begin on a supported framework version and migrate only reviewed application concepts and data.

## Status

Unmaintained platform experiment from 2015.
