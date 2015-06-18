# Autoloading

Autoloading in php-node is built upon [PSR-4](http://www.php-fig.org/psr/psr-4/) + [PSR-0](http://www.php-fig.org/psr/psr-0/).

## 1. Working Directory

As part of the *PSR-0* specifies, the autoloader always try to find in the working directory (web root) first, if no such file is found, it'll proceed to the directory mapping searches.

## 2. Base Directory Mappings

PSR-4 allows a portion of namespace(s) in a FQCN be translated into a base directory.

Base directories of a **namespace prefix**<sup>psr-4</sup> is defined in `.private/conf/modules.json` and is read by `System::__autoload` after bootstrap initialization.

php-node uses JSON mapping to bind namespace prefixes with base directories.

Consider the mapping below

```JSON
{
  "Cron": ".private/scripts/vendor/Cron/src/Cron",
  "Mustache": ".private/scripts/vendor/Mustache/src/Mustache",
  "Foo\\Bar\\*": ".private/scripts/vendor/FooBar",
  "*": [
    ".private/scripts"
  ]
}
```

If you are familiar with composer, the *vendor* directory should not be new to you. You define the dependency of your project and they will be installed there.

We have a tenancy to put all inaccessible files under `.private/`, leaving the web root clean.

This preserves the original behavior of vanilla PHP. If you have a project that is `spl_autoload` compatible, just drop it in and it should still work. You may then start the transition, file to file, while keeping the whole system intact.

### Wildcards

Wildcard mapping `*` is supported, when no specific prefix matches the current namespace, it will search upwards until a wildcard is matched. Base directory here will then be used instead.

_Note: `"*"`s are simply replaced with `".*"` and `preg_match()` is used against the current FQCN, so it will always be a greedy match._

For example, when FQCN `\Foo\Bar\ClassA` is requested, we have no exact match in the keys. All keys with an asterisk `*` is grabbed and matched against it.

## 3. Class Name Translation

Because of PSR-0, we also replaces underscores `_` in the class name with `DIRECTORY_SEPARATOR`, which allows a class file be placed further down the directory tree after all preceding namespaces are resolved.