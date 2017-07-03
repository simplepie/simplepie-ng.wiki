# [RDF Site Summary 1.0 Modules: Content](http://web.resource.org/rss/1.0/modules/content/)

_Update: v2.01, 2002-10-04_

## Authors

<dl>

<dt>[Gabe Beged-Dov](mailto:begeddov@jfinity.com), [JFinity Systems LLC](http://www.jfinity.com)</dt>

<dt>[Aaron Swartz](mailto:me@aaronsw.com), [AaronSw.com](http://www.aaronsw.com/)</dt>

<dt>[Eric van der Vlist](mailto:vdv@dyomedea.com), [Dyomedea](http://www.dyomedea.com)</dt>

</dl>

## <a name="version">Version</a>

**Latest Version:** [http://purl.org/rss/1.0/modules/content/](http://purl.org/rss/1.0/modules/content/)

<div class="version">DRAFT 2.01 2002-10-04 (Renamed headings - thanks, Bijan!) - [ASw](mailto:me@aaronsw.com)</div>

<div class="version">DRAFT 2.0 2002-08-06 (Added content:encoded -- not yet approved; changed affiliation) - [AS](mailto:me@aaronsw.com)</div>

<div class="version">1.02 2001-04-05 (Tweaked the copyright) [as](mailto:aaron@theinfo.org)</div>

<div class="version">1.01 2001-3-8 (Made content:encoding more clear) [as](mailto:aaron@theinfo.org)</div>

<div class="version">1.0 2001-3-8 (Approved by the WG and moved to standard)</div>

<div class="version">DRAFT 0.4 2001-2-6 (Cleaned up syntax and added encoding) [as](mailto:aaron@theinfo.org)</div>

<div class="version">DRAFT 0.31 2000-12-26 (Updated stylesheet) [as](mailto:aaron@theinfo.org)</div>

<div class="version">DRAFT 0.3 2000-12-13 (Removed content:stylesheet attribute; changed content:format to an rdf:resource) [as](mailto:aaron@theinfo.org)</div>

<div class="version">DRAFT 0.2 2000-08-17 (Added content:stylesheet attribute) [as](mailto:aaron@theinfo.org)</div>

<div class="version">DRAFT 0.1 2000-08-16</div>

## <a name="status">Status</a>

Section one is official, [approved 2001-3-1](http://logicerror.com/rss-votes-content).
Section two is a draft, please send feedback to [Aaron](mailto:me@aaronsw.com) or [the list](mailto:rss-dev@yahoogroups.com).

## <a name="rights">Rights</a>

Copyright © 2000-2002 by the Authors.

Permission to use, copy, modify and distribute the RDF Site Summary 1.0 Content Module Specification and its accompanying documentation for any purpose and without fee is hereby granted in perpetuity, provided that the above copyright notice and this paragraph appear in all copies. The copyright holders make no representation about the suitability of the specification for any purpose. It is provided "as is" without expressed or implied warranty.

This copyright applies to the RDF Site Summary 1.0 Content Module Specification and accompanying documentation and does not extend to the RSS Module's format itself.

## <a name="description">Description</a>

A module for the actual content of websites, in multiple formats.

## <a name="namespaces">Namespace Declarations</a>

*   **xmlns:content="http://purl.org/rss/1.0/modules/content/"**

## Updated Syntax

**This section is a draft and has not yet been approved by the WG.**

### content:encoded

An element whose contents are the entity-encoded or CDATA-escaped version of the content of the item. Example:

<pre><content:encoded><![CDATA[<p>What a <em>beautiful</em> day!</p>]]></content:encoded></pre>

### Example

<pre><?xml version="1.0" encoding="utf-8"?> 

<rdf:RDF 
  xmlns:rdf="http://www.w3.org/1999/02/22-rdf-syntax-ns#" 
  <span class="example-other">xmlns:content="http://purl.org/rss/1.0/modules/content/"</span>
  xmlns="http://purl.org/rss/1.0/"
> 

  <channel rdf:about="http://example.org/rss.rdf">
    <title>Example Feed</title>
    <link>http://www.example.org</link>
    <description>Simply for the purpose of demonstration.</description>

    <items>
      <rdf:Seq>
        <rdf:li resource="http://example.org/item/" />
      </rdf:Seq>
    </items>

  </channel>

  <item rdf:about="http://example.org/item/">
    <title>The Example Item</title> 
    <link>http://example.org/item/</link>
    <span class="example-other"><content:encoded></span><![CDATA[<p>What a <em>beautiful</em> day!</p>]]><span class="example-other"></content:encoded></span>
  </item> 
</rdf:RDF></pre>

## <a name="syntax">Original Syntax</a>

### content:items

**content:items** is a sub-element of an RSS item or channel. It is used as follows:

<pre><content:items>
  <rdf:Bag>
    <rdf:li>
      <content:item>
        <span class="example-other"><!-- Use content:item as described below --></span>
      </content:item>
    </rdf:li>
    <span class="example-other"><!-- Optionally, include as many more content:item elements as needed. --></span>
  </rdf:Bag>
</content:items></pre>

### content:item

A content:item describes a single version of the content for its parent item. If the content is available on the Web at a specific address, content:item has an rdf:about attribute containg the URI of the content.

<pre><span class="example-other"><!-- Without a URI: --></span>
<content:item>
  <span class="example-other"><!-- information about the item goes here --></span>
</content:item>

<span class="example-other"><!-- With a URI: --></span>
<content:item <span class="example-rdf">rdf:about="http://example.org/item/content.png"</span>>
  <span class="example-other"><!-- information about the item goes here --></span>
</content:item>
</pre>

A content:item can include the following sub-elements:

### content:format

**Required.** An empty element with an rdf:resource attribute that points to a URI representing the format of the content:item. Suggested best practice is to use [the list of RDDL natures](http://www.rddl.org/natures).

<pre><content:format rdf:resource="http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict" /></pre>

### rdf:value

**Required if no URI is defined for the content:item.** Includes the content of the content:item. This is encoded as specified by content:encoding. If the content is included as unencoded XML, then the attribute rdf:parseType="Literal" should be used as to not confuse RDF parsers.

### content:encoding

**Optional.** An empty element with an rdf:resource attribute that points to a URI representing the encoding of the content:item. An encoding is a reversable method of including content within the RSS file.

If no encoding is specified, it should be assumed that the content is included as character data, like so:

<pre><span class="example-rdf"><rdf:value></span>This is &lt;em&gt;very&lt;/em&gt; cool.<span class="example-rdf"></rdf:value></span></pre>

or

<pre><span class="example-rdf"><rdf:value></span><![CDATA[This is <em>very</em> cool.]]!><span class="example-rdf"></rdf:value></span></pre>

If the document is encoded as well-formed XML, the URI [http://www.w3.org/TR/REC-xml#dt-wellformed](http://www.w3.org/TR/REC-xml#dt-wellformed) should be used. An example of well-formed XML is:

<pre><span class="example-rdf"><rdf:value></span>This is <em>very</em> cool.<span class="example-rdf"></rdf:value></span></pre>

An example of a content:encoding exlement is:

<pre><content:encoding rdf:resource="http://www.w3.org/TR/REC-xml#dt-wellformed" /></pre>

### <a name="example">Example</a>

<pre><?xml version="1.0" encoding="utf-8"?> 

<rdf:RDF 
  xmlns:rdf="http://www.w3.org/1999/02/22-rdf-syntax-ns#" 
  <span class="example-other">xmlns:content="http://purl.org/rss/1.0/modules/content/"</span>
  xmlns="http://purl.org/rss/1.0/"
> 

  <channel rdf:about="http://example.org/rss.rdf">
    <title>Example Feed</title>
    <link>http://www.example.org</link>
    <description>Simply for the purpose of demonstration.</description>

    <items>
      <rdf:Seq>
        <rdf:li resource="http://example.org/item/" />
      </rdf:Seq>
    </items>

  </channel>

  <item rdf:about="http://example.org/item/">
    <title>The Example Item</title> 
    <link>http://example.org/item/</link>
    <span class="example-other"><content:items></span><span class="example-rdf"><rdf:Bag>
      <rdf:li></span><span class="example-other"><content:item>
        <content:format</span> <span class="example-rdf">rdf:resource="http://www.w3.org/1999/xhtml"</span> <span class="example-other">/>
        <content:encoding</span> <span class="example-rdf">rdf:resource="http://www.w3.org/TR/REC-xml#dt-wellformed"</span> <span class="example-other">/></span>
        <span class="example-rdf"><rdf:value rdf:parseType="Literal" xmlns="http://www.w3.org/1999/xhtml"></span>
          <em>This is <strong>very</strong></em> <strong>cool</strong>.
        <span class="example-rdf"></rdf:value></span>
      <span class="example-other"></content:item></span><span class="example-rdf"></rdf:li><rdf:li></span><span class="example-other"><content:item>
        <content:format</span> <span class="example-rdf">rdf:resource="http://www.w3.org/TR/html4/"</span> <span class="example-other">/></span>
        <span class="example-rdf"><rdf:value></span><![CDATA[<em>This is<strong>very</em> cool</strong>.]]><span class="example-rdf"></rdf:value></span>
      <span class="example-other"></content:item></span><span class="example-rdf"></rdf:li><rdf:li></span><span class="example-other"><content:item rdf:about="http://example.org/item/content-here.txt">
        <content:format rdf:resource="http://www.isi.edu/in-notes/iana/assignments/media-types/text/plain" /></span>
        <span class="example-rdf"><rdf:value></span>This is &gt;very cool&lt;.<span class="example-rdf"></rdf:value></span>
      <span class="example-other"></content:item></span><span class="example-rdf"></rdf:li><rdf:li></span><span class="example-other"><content:item rdf:about="http://example.org/item/content.svg">
        <content:format rdf:resource="http://www.w3.org/2000/svg" />
      </content:item></span><span class="example-rdf"></rdf:li>
    </rdf:Bag></span><span class="example-other"></content:items></span>

  </item> 

</rdf:RDF></pre>