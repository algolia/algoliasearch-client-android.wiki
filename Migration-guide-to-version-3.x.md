# Overview

Version 3 brought a few incompatible changes to the Android client's public interface. This guide will help you adapt your code to work with the new version.

This guide only focuses on incompatible changes. For a complete list of all changes, please refer to `ChangeLog.md` at the root of the repository.


# Changes

## Client class

- The `APIClient` class is now called `Client`.

- If you used to specify the `enableDsn` and/or `dsnHost` when constructing an `APIClient`, remove those parameters as they are no longer supported.

- If you used to specify hosts when constructing an `APIClient`:
    1. *First consider whether you really need to do so.* The default hosts leverage our fault-tolerant DNS and are highly recommended in most use cases.
    2. If you really need to specify hosts, use an array (`String[]`) instead of a list (`List<String>`).

## Asynchronous methods

- Methods have been renamed to use an `Async` suffix (note the lowercase S) instead of `ASync`.

- **All asynchronous methods now use a new, unique listener** called `CompletionHandler`. Its interface contains a **single method** used for both success and error cases. In addition to simplifying the code and aligning the Android client with other languages, this makes it possible to use Java 8 *lambda expressions*. You will have to **rewrite all your listeners** accordingly.


## Query parameters

- Some parameters have been renamed to match the name of the [REST API](https://www.algolia.com/doc/rest).

- The type of some parameters has changed for better type safety.

- For parameters taking a list of strings, arrays (`String[]`) are now used instead of lists (`List<String>`), making it possible to leverage **variable arguments**.

- Enum values have been renamed to better match those in the [REST API](https://www.algolia.com/doc/rest).


NOTE: All parameters from the [REST API](https://www.algolia.com/doc/rest) are now supported. If you think one is missing, please feel free to create a GitHub issue. Then, you may use the `Query.set()` low-level method to set the parameter as a raw string until the missing parameter is implemented.


## Miscellaneous

- Accessors to obsolete security HTTP headers have been removed (`APIClient.setSecurityTags()`, `APIClient.setUserToken()`). If you need them:
    1. First please consider migrating to **secured API keys**, which are now the preferred way to deal with per-user authorization.
    2. If you really need the legacy headers, you may set them via `Client.setHeaders()`.

- Operations requiring an admin API key have been removed. For obvious security reasons, the admin key should *never* be used on the client side. There is no plan to reintegrate those features.

- `@NonNull` annotations are consistently used throughout the API wherever a parameter is mandatory. Please respect them, otherwise your code is likely to crash!
