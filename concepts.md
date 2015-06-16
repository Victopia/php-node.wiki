# Design Concepts

This page holds a list of concepts when designing the php-node framework.

1. Single Point of Entry

    All incoming requests are routed to `gateway.php`, the framework is then bootstrapped and requests are handled by further logics.

    I wanted to handles CLI logics with the same mechanism, it is still a challenge to normalize both into a *Request* interface without compromising features.

1. Chain Resolving Mechanism

    Requests are resolved by a list of resolvers, registered in `gateway.php`. A single request URI may possibly be handled by more than one resolver.

    For example, a request to `foo.min.css` could means a real-time compile from `foo.less` to `foo.css` by **LessCompiler**, and then minified into `foo.min.css` by **CSSMinifier**, and lastly send to the output buffer by **FileResolver**.

    Note that although this is somewhat inspired by the router pattern (vertical system blocks), I slices the system by features available (horizontal system blocks). This made extending new functions more easily.

1. Event driven

    This is (almost) an exact copy of the `EventEmitter` in node.js, with method alias from `jQuery` and vanilla Javascript. This does not mean much in PHP, as the thread life-cycle will not survive the next request.

    This is also starting point for cross-request events, and/or method triggers.<br />
    *Note: I made this for data models*

    *TODO: Rewrite core functions and framework classes with the `EventEmitter` pattern.*

1. Coding Styles

    I try my best to follow a number of major coding guide in PHP (esp. best practises):
    - [Zend Framework coding standard](http://framework.zend.com/manual/1.12/en/coding-standard.html)
    - [PEAR Coding Standards](http://pear.php.net/manual/en/standards.php)
    - [php-fig](http://www.php-fig.org/) and the PSR-X specifications

    This project implements the `__autoload` magic function and follows `PSR-4` with it.<br />
    *TODO: Make it compatible with [spl_autoload_register](http://php.net/manual/en/function.spl-autoload-register.php)*

    The current implementation of `Request` and `Response` is an abstract sense of PSR-7, will be rewritten when I have a grasp of the whole idea.

1. Anti Object Oriented

    Utility based system design, classes are scattered across files, and should only be loaded (autoloaded) when they are needed. This also helps minimize code bloating, developers should understand what the file do in a few minutes of code reading.

1. Anti MVC

    To better separates server-clients, there is no such thing as MVC. In the current era, web systems are forcefully separated into two main parts:
    - Data-Model API
    - MVVM Interface

    This essentially translates to the good old server-client programming.

    The php-node framework do not contains a hard-wired template logic.

    See [renderers](https://github.com/Victopia/php-node/wiki/renderers) for more information.

1. Services as API

    One of the core function (written as resolver) is the `WebServiceResolver`, this enables users to create a HTTP API to interface with front end MVVM clients with ease. This currently supports `JSON` and `XML` format, by the `Response` class.

    *Note: Response class is likely to be rewritten*

    *Note 2: Still no proper refactoring of content negotiation in a resolver-like pattern in my mind.*

1. Data Object Normalization

    Lets admit that `PDO` sucks, it does nothing but breaks compatibility and does not help at all. I have done two levels of normalization in these years, `core\Database` and `core\Node`. The former one is meant to be interchangeable for different databases and the latter one simply inspired by `MongoDB` and its `MongooseJS` ODM.

    `core\Database` will be refactored into an interface when I start to support other relational databases. *Note: I'll likely start with MS SQL*

    `core\Node` is likely to change when I start to support NoSQLs, such as `MongoDB` and `Redis`.

1. Integrated Data Models

    This is a more high level design, which involves

    1. A wrapper class `AbstractModel` that calls `core\Node` on change, and
    1. Validates incoming data and manipulates database with a JSON schema, and
    1. A service class `_` (Currently named with an underscore) which automatically serves all data models, and
    1. Routing policies handled by `AuthenticationResolver`.
    1. Generates a customizeable form with the designated JSON schema.

    This is mainly designed around an idea that a single format of schema handles most of the coding, further logics can be dropped in on multiple levels. Some examples are

    1. form schema in `angular-schema-form` to customize fields
    1. Extendable methods **before** and **after** CRUD operations in data models.

1. Functional Programming

    `functions.php` is the current implementation of all handy functions, try to apply as much functional pattern as possible.

1. Error Tolerance

    Bundled functions should always be tolerant to setup errors and have a way to fallback. For example when database connection is not available, database errors should be ignored and default values are returned.

    This prevents users from diving into the framework code when they don't need to.

1. Error Handling

    Even when exceptions are thrown, the should still follows the resolver chain, do proper logging and content negotiations with front end.

*[Author Note @ 16 Jun, 2015 23:13] Tired, TBC ~~~~*