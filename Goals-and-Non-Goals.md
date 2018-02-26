<details>
<summary>
<b>Table of Contents</b>
</summary>

* [High\-Level Goals and Guiding Principles](#high-level-goals-and-guiding-principles)
  * [Targeting professional\-grade software engineers](#targeting-professional-grade-software-engineers)
  * [Complies with PSR recommendations and drafts](#complies-with-psr-recommendations-and-drafts)
  * [Non\-validating parser](#non-validating-parser)
  * [Feed formats are supported using Middleware](#feed-formats-are-supported-using-middleware)
  * [High performance](#high-performance)
  * [Memory efficiency and consistency](#memory-efficiency-and-consistency)
* [Explicit Non\-Goals](#explicit-non-goals)
  * [Backwards\-compatibility with SimplePie 1\.x](#backwards-compatibility-with-simplepie-1x)
  * [WordPress compatibility](#wordpress-compatibility)
  * [Compatibility with older/historic versions of PHP](#compatibility-with-olderhistoric-versions-of-php)
  * [Will probably not work with shared hosting providers](#will-probably-not-work-with-shared-hosting-providers)
</details>

## High-Level Goals and Guiding Principles

These guidelines will be used to determine how SimplePie NG gets built, which features get accepted, and where we spend our time and attention.

### Targeting professional-grade software engineers

A minimum-level of knowledge about PHP and its ecosystem are expected. Users should understand the difference between _Unit_ and _Integration_ testing, how Composer works, PHP Namespaces, Types (including type casting, type hinting, return types, and nullables), and general PHP-isms.

### Complies with PSR recommendations and drafts

Our code linter and static analysis tools enforce PSR-1, PSR-2, PSR-12, and other best practices. Logging adheres to PSR-3. Autoloading and file structure adheres to PSR-4. PHPDoc docblocks adhere to PSR-5 (Draft). Caching will adhere to PSR-6 and PSR-16. Feeds are provided to SimplePie NG using PSR-7 streams.

### Non-validating parser

SimplePie NG should expose the data in the feed, without determining whether or not that data is _right_ or _wrong_. It should adhere to the rules of XML, JSON, and HTML, while making the allowances for real-world feeds that it can without breaking compatibility for other feeds. It should take hints from the feed specification about how to handle the data it encounters (e.g., Atom 1.0 defines one [`<author>` per `<entry>`](https://github.com/simplepie/simplepie-ng/wiki/Spec%3A-Atom-1.0#421-the-atomauthor-element), so we will not look for more than one) but it does not validate the data it finds (e.g., that an [author's email address](https://github.com/simplepie/simplepie-ng/wiki/Spec%3A-Atom-1.0#323-the-atomemail-element) is a real email address).

### Feed formats are supported using Middleware

There is no “core” or “built-in” feed format support. Middleware must exist for every feed format that is supported, and there should be a 1:1 relationship between a specification and its middleware (i.e., one middleware should not add support for multiple feed formats).

### High performance

We want SimplePie NG to be as fast as it can possibly be. We should use performant PHP calls, be intelligent about the efficiency of our algorithms, and run regular benchmarks to ensure that we are maintaining our performance.

### Memory efficiency and consistency

We want SimplePie NG to be as memory-efficient as it can possibly be. We want to keep a low overhead, and use memory responsibly. For example, memoization is a _high-leverage_ form of memory usage. We allow some amount of memory to be used responsibly in order to enable better performance.

We also want to enable predictable, consistent memory usage. We should see linear increases _(Oⁿ)_ in memory usage as more feeds (e.g., XML nodes and their content, JSON files) are added — not exponential memory growth. We also want to ensure that well-engineered consumption of SimplePie NG should enable consistent memory usage.

## Explicit Non-Goals

These are things that we explicitly don't care about. If someone suggests that we should do a thing because of one of these reasons, we will point out that we absolutely don't care about these reasons.

### Backwards-compatibility with SimplePie 1.x

This is an entirely new project, whose API has been designed 13 years after the original API. While some of the core concepts should be familiar, API similarities should be considered coincidental.

_You should expect_ that that the API won't be the same as SimplePie 1.x.

### WordPress compatibility

WordPress targets an entirely different kind of user than SimplePie NG. WordPress also targets a lower version of PHP than SimplePie NG does. WordPress users tend to not be predominantly PHP software engineers. For these reasons and more, WordPress support is a non-goal.

_You should expect_ that that SimplePie NG will not work with WordPress. Be pleasantly surprised if it does, and don't expect it to continue.

### Compatibility with older/historic versions of PHP

We're starting with support for 7.2 and moving forward from there. As new versions of PHP are released, expect that we will adopt them as soon as our dependencies do. As the project matures, we will look into SLAs and LTS releases. We're not there yet.

_You should expect_ that SimplePie NG will never work with PHP 7.1 and older. See [[PHP Version Support]] for more information.

### Will probably not work with shared hosting providers

Managed, shared hosting providers typically lack support for the latest software. They often have too many users on the same box (over-selling, over-provisioning). Many times they lack basics such as Zend OpCache. There can be a great many variables when it comes to supporting shared hosts that [it isn't worth the support burden](https://github.com/simplepie/simplepie-ng/issues/32).

_You should expect_ that you will need to use a VPS (e.g., [Linode](https://www.linode.com), [Digital Ocean](https://www.digitalocean.com), [Amazon Lightsail](https://amazonlightsail.com)), an infrastructure service (e.g., [Amazon Web Services](https://aws.amazon.com), [Google Cloud Platform](https://cloud.google.com), [Microsoft Azure](https://azure.microsoft.com)), or a cloud platform service (e.g., [Heroku](https://www.heroku.com)) where you can manage your own packages and environment.

Oh, or [Docker](https://www.docker.com).