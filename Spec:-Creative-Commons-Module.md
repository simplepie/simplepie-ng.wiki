# [Creative Commons Namespace for RSS](http://www.rssboard.org/creative-commons)

_Editor's Note: This is version 1.11 of this document, published Oct. 18, 2006._

## Introduction

The Creative Commons namespace enables a syndication feed in [RSS 2.0](http://www.rssboard.org/rss-specification) format to indicate the copyright license that applies to an entire feed or specific items in the feed.

Although the namespace takes its name from the [Creative Commons](http://www.creativecommons.org/) set of content-sharing licenses, it potentially MAY be used with other licenses.

Creative Commons offers [11 licenses](http://creativecommons.org/licenses/) that could be applied to the content of an RSS feed.

This namespace requires the `http://backend.userland.com/creativeCommonsRssModule` declaration in the RSS element.

```xml
<rss xmlns:creativeCommons="http://backend.userland.com/creativeCommonsRssModule">
```

A [sample feed](http://www.rssboard.org/files/creative-commons-namespace.xml) demonstrates how to incorporate elements from this namespace in an RSS 2.0 feed.

## Conventions

In this documentation, the key words MAY, MUST, MUST NOT, OPTIONAL, RECOMMENDED, REQUIRED, SHALL, SHALL NOT, SHOULD, and SHOULD NOT are to be interpreted as described in [RFC 2119](http://tools.ietf.org/html/rfc2119).

## Channel License

The `<license>` element, when present in a [channel](http://www.rssboard.org/rss-specification#requiredChannelElements), indicates that the feed's content has been made available under a copyright license (OPTIONAL).

The element's value MUST be a URL that identifies the license.

```xml
<creativeCommons:license>http://creativecommons.org/licenses/by-nc-sa/2.5/</creativeCommons:license>
```

A channel MAY contain more than one `<license>` element to indicate its availability under additional licenses.

## Item License

The `<license>` element, when present in an [item](http://www.rssboard.org/rss-specification#hrelementsOfLtitemgt), indicates the item's availability under a copyright license (OPTIONAL).

The element's value MUST be a URL that identifies the license.

```xml
<creativeCommons:license>http://creativecommons.org/licenses/by-sa/2.5/</creativeCommons:license>
```

An item MAY contain more than one `<license>` element to indicate its availability under additional licenses.

The item's license takes precedence over the feed's license when both are present.

## Example

Here's a file that illustrates the use of the `<license>` element.

```xml
<?xml version="1.0"?>
<rss version="2.0"
    xmlns:creativeCommons="http://backend.userland.com/creativeCommonsRssModule">

    <channel>
        <title>Scripting News</title>
        <link>http://www.scripting.com/</link>
        <description>A weblog about scripting and stuff like that.</description>
        <language>en-us</language>
        <copyright>Copyright 1997-2002 Dave Winer</copyright>
        <lastBuildDate>Mon, 16 Dec 2002 13:00:02 GMT</lastBuildDate>
        <docs>http://backend.userland.com/rss</docs>
        <generator>Radio UserLand v8.0.5</generator>
        <managingEditor>dave@userland.com</managingEditor>
        <webMaster>dave@userland.com</webMaster>

        <creativeCommons:license>http://www.creativecommons.org/licenses/by-nd/1.0</creativeCommons:license>

        <item>
            <description>Creative Commons &lt;a href=&quot;http://www.creativecommons.org/press-releases/entry/3476&quot;&gt;press release&lt;/a&gt;. &quot;People want to bridge the public domain with the realm of private copyrights,&quot; said Stanford Law Professor and Creative Commons Chairman Lawrence Lessig. </description>
            <pubDate>Mon, 16 Dec 2002 12:48:41 GMT</pubDate>
            <guid>http://scriptingnews.userland.com/backissues/2002/12/16#When:4:48:41AM</guid>
        </item>
        <item>
            <description>&lt;a href=&quot;http://www.creativecommons.org/&quot;&gt;&lt;img src=&quot;http://www.creativecommons.org/icon/sa/standard.gif&quot; width=&quot;32&quot; height=&quot;32&quot; align=&quot;left&quot; hspace=&quot;5&quot; vspace=&quot;5&quot; border=&quot;0&quot;&gt;&lt;/a&gt;This morning Creative Commons opened up a formerly private part of their site containing enumerations of the different &lt;a href=&quot;http://www.creativecommons.org/licenses/&quot;&gt;licenses they support&lt;/a&gt;. It's very simple. A document, a weblog, a RSS file, a PDF or whatever, can specify which license applies. On the CC site, they tell you how to do it with RDF, but I'm interested in a solution that can be used in RSS 2.0 files, so we can in turn add a user interface to Rado and Manila (and others can do it for other authoring tools) that tie into the CC system. I totally support the idea of lawyers helping creative people instead of imprisoning us, but I can't convert everything I do to RDF to do that. Tonight is their launch. I'm toing it. If we can get a namespace defined and vetted today, I can announce our support tonight. An &lt;a href=&quot;http://www.google.com/search?hl=en&amp;lr=&amp;ie=UTF-8&amp;oe=UTF-8&amp;safe=off&amp;q=%22on+internet+time%22&quot;&gt;Internet-Time&lt;/a&gt; solution to remind us we used to have a Can-Do attitude. </description>
            <pubDate>Mon, 16 Dec 2002 12:21:08 GMT</pubDate>
            <guid>http://scriptingnews.userland.com/backissues/2002/12/16#When:4:21:08AM</guid>

            <creativeCommons:license>http://www.creativecommons.org/licenses/by-nc/1.0</creativeCommons:license>
        </item>
    </channel>
</rss>
```

## License

Copyright 2006 [RSS Advisory Board](http://www.rssboard.org/). Redistribution and reuse of this document is permitted under the terms of the Creative Commons [Attribution-ShareAlike 2.0](http://creativecommons.org/licenses/by-sa/2.0/) license.

## Credits

The Creative Commons Namespace for RSS was created by Dave Winer. Comments and corrections regarding this document are encouraged on the [RSS-Public](http://groups.yahoo.com/group/rss-public) mailing list.