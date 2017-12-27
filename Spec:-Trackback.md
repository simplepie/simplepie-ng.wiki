# [Trackback Namespace for RSS](http://www.rssboard.org/trackback)

_Editor's Note: This is version 1.1 of this document, published Oct. 19, 2006._

<details>
<summary>
<b>Table of Contents</b>
</summary>

* [Introduction](#introduction)
* [Conventions](#conventions)
* [Declaration](#declaration)
* [Elements](#elements)
    * [&lt;trackback:about&gt;](#trackbackabout)
    * [&lt;trackback:ping&gt;](#trackbackping)
* [License](#license)
* [Credits](#credits)
</details>

## Introduction

The Trackback namespace enables an [RSS 1.0](http://web.resource.org/rss/1.0/) or [RSS 2.0](http://www.rssboard.org/rss-specification) syndication feed to support [trackback](http://www.sixapart.com/pronet/docs/trackback_spec), a protocol for peer-to-peer communication between web sites that publish related content.

In its simplest form, trackback is a means of sending a message that lets a site know you've published a link to one of its pages.

The message, which is called a _trackback ping_, conveys three pieces of information from the sender to another site:

1. I have published a web page about something on your site.
1. Here's a text excerpt of what I have written.
1. Here's a link to the page.

In order to work, both the sender and the receiver must support the trackback protocol. Trackback pings are collected automatically and often presented in a manner similar to visitor comments.

The ping must be sent to a _trackback URL_, a script that understands trackback and can do something useful with the information. The trackback URL identifies the page that's being linked on the sender's site.

## Conventions

In this documentation, the key words MAY, MUST, MUST NOT, OPTIONAL, RECOMMENDED, REQUIRED, SHALL, SHALL NOT, SHOULD, and SHOULD NOT are to be interpreted as described in [RFC 2119](http://tools.ietf.org/html/rfc2119).

## Declaration

The Trackback namespace requires the `http://madskills.com/public/xml/rss/module/trackback/` declaration in the RSS element.

```xml
<rss xmlns:trackback="http://madskills.com/public/xml/rss/module/trackback/">
```

Sample feeds demonstrate how to incorporate elements from this namespace in an [RSS 1.0](http://www.rssboard.org/files/trackback-namespace-rss-1.xml) or [RSS 2.0](http://www.rssboard.org/files/trackback-namespace-rss-2.xml) feed.

## Elements

### `<trackback:about>`

The <span class="element">about</span> element, when present in an [item](http://www.rssboard.org/rss-specification#hrelementsOfLtitemgt), identifies a trackback URL on another site that was pinged in response to the item (OPTIONAL).

An RSS 1.0 feed MUST define the URL as the value of the element's `resource` attribute in the RDF namespace.

```xml
<trackback:about rdf:resource="http://ekzemplo.com/tb.cgi?tb\_id=180"/>
```

An RSS 2.0 feed MUST define the URL as the element's value.

```xml
<trackback:about>http://ekzemplo.com/tb.cgi?tb_id=180</trackback:about>
```

An item MAY contain more than one `<trackback:about>` element.

### `<trackback:ping>`

The `<trackback:ping>` element, when present in an [item](http://www.rssboard.org/rss-specification#hrelementsOfLtitemgt), identifies the item's trackback URL (OPTIONAL).

An RSS 1.0 feed MUST define the URL as the value of the element's `resource` attribute in the RDF namespace.

```xml
<trackback:ping rdf:resource="http://dallas.example.com/trackback.php?id=3135"/>
```

An RSS 2.0 feed MUST define the URL as the element's value.

```xml
<trackback:ping>http://dallas.example.com/trackback.php?id=3135</trackback:ping>
```

An item MUST NOT contain more than one `<trackback:ping>` element.

## License

Copyright &copy; 2006 [RSS Advisory Board](http://www.rssboard.org/). Redistribution and reuse of this document is permitted under the terms of the Creative Commons [Attribution-ShareAlike 2.0](http://creativecommons.org/licenses/by-sa/2.0/) license.

## Credits

The Trackback Namespace for RSS was created by [Justin Klubnik](http://justin.madskills.com), [Benjamin Trott](http://ben.stupidfool.org/) and [Mena Trott](http://www.sixapart.com/about/corner/). Comments and corrections regarding this document are encouraged on the [RSS-Public](http://groups.yahoo.com/group/rss-public) mailing list.
