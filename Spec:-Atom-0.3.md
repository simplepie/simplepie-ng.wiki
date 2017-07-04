| **<span class="RFC"> RFC </span>**
<span class="hotText"></span> |
| [** TOC **](#rfc.toc) |

| APE (Atom/Pie/Echo) Working Group   | M Nottingham  |
 December 2003  |

<div align="right"><span class="title">The Atom Syndication Format 0.3 (PRE-DRAFT)</span></div>

<div align="right"><span class="filename">draft-nottingham-atom-format-02</span></div>

# Abstract

This specification describes version 0.3 of the Atom, an XML-based Web content and metadata syndication format.

# Editorial Notes

This draft is made available for historical purposes only; DO NOT implement it or ship products conforming to it. This work has migrated to the [ATOMPUB Working Group](http://web.archive.org/web/20060811235523/http://www.ietf.org/html.charters/atompub-charter.html) in the IETF; see [RFC 4287](http://web.archive.org/web/20060811235523/http://www.ietf.org/rfc/rfc4287).

Discussion of this draft happens in two fora;

<dl>

<dd style="margin-top: .5em">The [Atom Syntax mailing list](http://web.archive.org/web/20060811235523/http://www.imc.org/atom-syntax/index.html)</dd>

<dd style="margin-top: .5em">The [Atom Wiki Web site](http://web.archive.org/web/20060811235523/http://www.intertwingly.net/wiki/pie/FrontPage)</dd>

</dl>

Comments and suggestions can be directed to the mailing list, whilst active development happens on the Wiki.

Sections called out [[like this]] indicate editorial notes that should be removed before final publication.

* * *

| **<span class="RFC"> RFC </span>**
<span class="hotText"></span> |
| [** TOC **](#rfc.toc) |

# <a name="rfc.toc">Table of Contents</a>

**1  [Introduction](#rfc.section.1)**
** 1.1  [Example](#rfc.section.1.1)**
** 1.2  [Conformance](#rfc.section.1.2)**
** 1.3  [Notational Conventions](#rfc.section.1.3)**
**2  [Atom Documents](#rfc.section.2)**
**3  [Common Atom Constructs](#rfc.section.3)**
** 3.1  [Content Constructs](#rfc.section.3.1)**
**  3.1.1  ["type" Attribute](#rfc.section.3.1.1)**
**  3.1.2  ["mode" Attribute](#rfc.section.3.1.2)**
** 3.2  [Person Constructs](#rfc.section.3.2)**
**  3.2.1  ["atom:name" Element](#rfc.section.3.2.1)**
**  3.2.2  ["atom:url" Element](#rfc.section.3.2.2)**
**  3.2.3  ["atom:email" Element](#rfc.section.3.2.3)**
** 3.3  [Date Constructs](#rfc.section.3.3)**
** 3.4  [Link Constructs](#rfc.section.3.4)**
**  3.4.1  ["rel" Attribute](#rfc.section.3.4.1)**
**  3.4.2  ["type" Attribute](#rfc.section.3.4.2)**
**  3.4.3  ["href" Attribute](#rfc.section.3.4.3)**
**  3.4.4  ["title" Attribute](#rfc.section.3.4.4)**
**4  [The "atom:feed" Element](#rfc.section.4)**
** 4.1  ["version" Attribute](#rfc.section.4.1)**
** 4.2  ["xml:lang" Attribute](#rfc.section.4.2)**
** 4.3  ["atom:title" Element](#rfc.section.4.3)**
** 4.4  ["atom:link" Element](#rfc.section.4.4)**
** 4.5  ["atom:author" Element](#rfc.section.4.5)**
** 4.6  ["atom:contributor" Element](#rfc.section.4.6)**
** 4.7  ["atom:tagline" Element](#rfc.section.4.7)**
** 4.8  ["atom:id" Element](#rfc.section.4.8)**
** 4.9  ["atom:generator" Element](#rfc.section.4.9)**
** 4.10  ["atom:copyright" Element](#rfc.section.4.10)**
** 4.11  ["atom:info" Element](#rfc.section.4.11)**
** 4.12  ["atom:modified" Element](#rfc.section.4.12)**
** 4.13  ["atom:entry" Element](#rfc.section.4.13)**
**  4.13.1  ["atom:title" Element](#rfc.section.4.13.1)**
**  4.13.2  ["atom:link" Element](#rfc.section.4.13.2)**
**  4.13.3  ["atom:author" Element](#rfc.section.4.13.3)**
**  4.13.4  ["atom:contributor" Element](#rfc.section.4.13.4)**
**  4.13.5  ["atom:id" Element](#rfc.section.4.13.5)**
**  4.13.6  ["atom:modified" Element](#rfc.section.4.13.6)**
**  4.13.7  ["atom:issued" Element](#rfc.section.4.13.7)**
**  4.13.8  ["atom:created" Element](#rfc.section.4.13.8)**
**  4.13.9  ["atom:summary" Element](#rfc.section.4.13.9)**
**  4.13.10  ["atom:content" Element](#rfc.section.4.13.10)**
**5  [Managing Feed State](#rfc.section.5)**
**6  [Embedding Atom in Other Formats](#rfc.section.6)**
**7  [Extending Atom](#rfc.section.7)**
**8  [IANA Considerations](#rfc.section.8)**
**9  [Security Considerations](#rfc.section.9)**
**§  [References](#rfc.references)**
**§  [Author's Address](#rfc.authors)**
**A  [Contributors](#rfc.section.A)**
**B  [Revision History](#rfc.section.B)**
**§  [Full Copyright Statement](#rfc.copyright)**

* * *

| [** TOC **](#rfc.toc) |

# <a name="rfc.section.1">1</a>  Introduction

<a name="rfc.section.1.p.1"></a>Atom is an XML-based file format intended to allow lists of information, known as "feeds", to be synchronised between publishers and consumers. Feeds are composed of a number of items, known as "entries", each with an extensible set of attached metadata. For example, each entry has a title.

<a name="rfc.section.1.p.2"></a>The primary use case that Atom addresses is for syndicating Web content such as Weblogs and news headlines to other Web sites and directly to consumers. However, nothing precludes it from being used for other purposes and types of content.

<a name="rfc.section.1.p.3"></a>Details of comunication protocols between software agents using Atom are to be found in the Atom API specification <font color="red"><tt><eref></tt></font><eref>http://bitworking.org/projects/atom/draft-gregorio-09.html</eref><font color="red"><tt></eref></tt></font>.

<a name="rfc.section.1.p.4"></a>[[ more motivation / design principles ]]

## <a name="rfc.section.1.1">1.1</a>  Example

<a name="rfc.figure.u.1"></a>

A minimal, single-entry Atom feed serialized as XML 1.0:

<pre><?xml version="1.0" encoding="utf-8"?>
<feed version="0.3" xmlns="http://purl.org/atom/ns#">
  <title>dive into mark</title>
  <link rel="alternate" type="text/html" 
   href="http://diveintomark.org/"/>
  <modified>2003-12-13T18:30:02Z</modified>
  <author>
    <name>Mark Pilgrim</name>
  </author>
  <entry>
    <title>Atom 0.3 snapshot</title>
    <link rel="alternate" type="text/html" 
     href="http://diveintomark.org/2003/12/13/atom03"/>
    <id>tag:diveintomark.org,2003:3.2397</id>
    <issued>2003-12-13T08:29:29-04:00</issued>
    <modified>2003-12-13T18:30:02Z</modified>
  </entry>
</feed>
</pre>

## <a name="rfc.section.1.2">1.2</a>  Conformance

<a name="rfc.section.1.2.p.1"></a>[[ talk about atom documents and atom consumers, and how requirements are placed on them ]]

## <a name="rfc.section.1.3">1.3</a>  Notational Conventions

<a name="rfc.section.1.3.p.1"></a>The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in [[RFC2119]](#RFC2119 "Key words for use in RFCs to Indicate Requirement Levels").

<a name="rfc.section.1.3.p.2"></a>This specification uses XML Namespaces [[W3C.REC-xml-names-19990114]](#W3C.REC-xml-names-19990114 "Namespaces in XML") to uniquely identify XML elements and attribute names. It uses the following namespace prefixes for the indicated namespace URIs;

<a name="rfc.section.1.3.p.3"></a>

<dl>

<dt style="margin-top: .5em">"atom":</dt>

<dd>http://purl.org/atom/ns#</dd>

</dl>

<a name="rfc.section.1.3.p.4"></a>Note that the choice of any namespace prefix is arbitrary and not semantically significant.

<a name="rfc.section.1.3.p.5"></a>Atom is specified using the XML Infoset [[W3C.REC-xml-infoset-20011024]](#W3C.REC-xml-infoset-20011024 "XML Information Set"), but uses a shorthand for common terms; the phrase "Information Item" is not used when naming XML constructs.

<a name="rfc.section.1.3.p.6"></a>Therefore, when this specification uses the term "element," it is refering to an Element Information Item in Infoset terms. Likewise, when it uses the term "attribute," it is refering to an Attribute Information Item.

<a name="rfc.section.1.3.p.7"></a>Furthermore, when it indicates that the content of an element or attribute is a "string," it is referring to a set of one or more Character Information Items.

<a name="rfc.section.1.3.p.8"></a>[[children / contains]]

* * *

| [** TOC **](#rfc.toc) |

# <a name="rfc.section.2">2</a>  Atom Documents

<a name="rfc.section.2.p.1"></a>An Atom document is an XML document whose document element is the atom:feed element, as described below.

<a name="rfc.section.2.p.2"></a>Atom is specified in terms of the XML Infoset, and therefore may be serialized in a variety of fashions. However, the canonical serialization of an Atom document is XML 1.0, and this is the only serialization that can be identified with the "application/atom+xml" media type.

<a name="rfc.section.2.p.3"></a>Atom documents MAY have a Document Type Declaration.

<a name="rfc.section.2.p.4"></a>[[Entities]]

<a name="rfc.section.2.p.5"></a>Atom documents SHOULD NOT contain Processing Instructions, unless they are a commonly used convention outside the scope of Atom (e.g., the PI for XSLT processing).

<a name="rfc.section.2.p.6"></a>Atom documents MAY contain Comments wherever they are legal in XML.

<a name="rfc.section.2.p.7"></a>All elements and attributes in an Atom document MUST be namespace-qualified. Note that this requirement does not preclude the use of a default namespace.

<a name="rfc.section.2.p.8"></a>Any element in an Atom document MAY have an xml:base attribute. However, XML Base [[W3C.REC-xmlbase-20010627]](#W3C.REC-xmlbase-20010627 "XML Base") processing MUST NOT be applied to element or attribute content, unless that element or attribute's specification explicitly includes XML Base processing.

<a name="rfc.section.2.p.9"></a>Any element MAY have an xml:lang attribute whose content indicates the default natural language of the element's content. The content of this attribute element MUST be a registered language tag [[RFC3066]](#RFC3066 "Tags for the Identification of Languages"). When determining element content's natural language, the first xml:lang attribute encountered in that element's ancestors MUST be used.

<a name="rfc.section.2.p.10"></a>[[extensibility]]

* * *

| [** TOC **](#rfc.toc) |

# <a name="rfc.section.3">3</a>  Common Atom Constructs

<a name="rfc.section.3.p.1"></a>Many of Atom's elements share a few common structures. This section defines their requirements, for convenient reference by the appropriate element definitions.

<a name="rfc.section.3.p.2"></a>When an element is identified as being a construct, it inherits the corresponding requirements from that construct's definition in this section.

## <a name="rfc.section.3.1">3.1</a>  Content Constructs

<a name="rfc.section.3.1.p.1"></a>A Content construct is an element with arbitrary child content, whose properties are described by the following attributes:

### <a name="rfc.section.3.1.1">3.1.1</a>  "type" Attribute

<a name="rfc.section.3.1.1.p.1"></a>Content constructs MAY have a "type" attribute, whose value indicates the media type of the content. When present, this attribute's value MUST be a registered media type [[RFC2045]](#RFC2045 "Multipurpose Internet Mail Extensions (MIME) Part One: Format of Internet Message Bodies"). If not present, its value MUST be considered to be "text/plain".

### <a name="rfc.section.3.1.2">3.1.2</a>  "mode" Attribute

<a name="rfc.section.3.1.2.p.1"></a>Content constructs MAY have a "mode" attribute, whose value indicates the method used to encode the content. When present, this attribute's value MUST be listed below. If not present, its value MUST be considered to be "xml".

<a name="rfc.section.3.1.2.p.2"></a>

<dl>

<dt style="margin-top: .5em">"xml":</dt>

<dd>A mode attribute with the value "xml" indicates that the element's content is inline xml (for example, namespace-qualified XHTML).</dd>

<dt style="margin-top: .5em">"escaped":</dt>

<dd>A mode attribute with the value "escaped" indicates that the element's content is an escaped string. Processors MUST unescape the element's content before considering it as content of the indicated media type.</dd>

<dt style="margin-top: .5em">"base64":</dt>

<dd>A mode attribute with the value "base64" indicates that the element's content is base64-encoded [[RFC2045]](#RFC2045 "Multipurpose Internet Mail Extensions (MIME) Part One: Format of Internet Message Bodies"). Processors MUST decode the element's content before considering it as content of the the indicated media type.</dd>

</dl>

## <a name="rfc.section.3.2">3.2</a>  Person Constructs

<a name="rfc.section.3.2.p.1"></a>A Person construct is an element with the following children:

### <a name="rfc.section.3.2.1">3.2.1</a>  "atom:name" Element

<a name="rfc.section.3.2.1.p.1"></a>The "atom:name" element's content conveys a human-readable name for the author. It MAY be the name of a corporation or other entity no individual authors can be named. Person constructs MUST contain exactly one "atom:name" element, whose content MUST be a string.

### <a name="rfc.section.3.2.2">3.2.2</a>  "atom:url" Element

<a name="rfc.section.3.2.2.p.1"></a>The "atom:url" element's content conveys a URI associated with the author. Person constructs MAY contain an atom:url element, but MUST NOT contain more than one. The content of atom:url in a Person construct MUST be a URI [[RFC2396]](#RFC2396 "Uniform Resource Identifiers (URI): Generic Syntax").

<a name="rfc.section.3.2.2.p.2"></a>xml:base [[W3C.REC-xmlbase-20010627]](#W3C.REC-xmlbase-20010627 "XML Base") processing MUST be applied to the atom:url element.

### <a name="rfc.section.3.2.3">3.2.3</a>  "atom:email" Element

<a name="rfc.section.3.2.3.p.1"></a>The "atom:email" element's content conveys an e-mail address associated with the Person construct. Person constructs MAY contain an atom:email element, but MUST NOT contain more than one. Its content MUST be an e-mail address [[RFC2822]](#RFC2822 "Internet Message Format").

<a name="rfc.section.3.2.p.2"></a>Ordering of the element children of Person constructs MUST NOT be considered significant.

## <a name="rfc.section.3.3">3.3</a>  Date Constructs

<a name="rfc.section.3.3.p.1"></a>A Date construct is an element whose child content is a W3C Date-Time string [[W3C.NOTE-datetime-19980827]](#W3C.NOTE-datetime-19980827 "Date and Time Formats").

## <a name="rfc.section.3.4">3.4</a>  Link Constructs

<a name="rfc.section.3.4.p.1"></a>A Link construct is an element that MUST NOT have any child content, and has the following attributes:

### <a name="rfc.section.3.4.1">3.4.1</a>  "rel" Attribute

<a name="rfc.section.3.4.1.p.1"></a>The "rel" attribute indicates the type of relationship that the link represents. Link constructs MUST have a rel attribute, whose value MUST be a string, and MUST be one of the values enumerated in the Atom API specification <font color="red"><tt><eref></tt></font><eref>http://bitworking.org/projects/atom/draft-gregorio-09.html</eref><font color="red"><tt></eref></tt></font>.

### <a name="rfc.section.3.4.2">3.4.2</a>  "type" Attribute

<a name="rfc.section.3.4.2.p.1"></a>The "type" attribute indicates an advisory media type; it MAY be used as a hint to determine the type of the representation which should be returned when the URI in the href attribute is dereferenced. Note that the type attribute does not override the actual media type returned with the representation.

<a name="rfc.section.3.4.2.p.2"></a>Link constructs MUST have a type attribute, whose value MUST be a registered media type [[RFC2045]](#RFC2045 "Multipurpose Internet Mail Extensions (MIME) Part One: Format of Internet Message Bodies").

### <a name="rfc.section.3.4.3">3.4.3</a>  "href" Attribute

<a name="rfc.section.3.4.3.p.1"></a>The "href" attribute contains the link's URI. Link constructs MUST have a href attribute, whose value MUST be a URI [[RFC2396]](#RFC2396 "Uniform Resource Identifiers (URI): Generic Syntax").

<a name="rfc.section.3.4.3.p.2"></a>xml:base [[W3C.REC-xmlbase-20010627]](#W3C.REC-xmlbase-20010627 "XML Base") processing MUST be applied to the atom:url element.

### <a name="rfc.section.3.4.4">3.4.4</a>  "title" Attribute

<a name="rfc.section.3.4.4.p.1"></a>The "title" attribute conveys human-readable information about the link. Link constructs MAY have a title attribute, whose value MUST be a string.

* * *

| [** TOC **](#rfc.toc) |

# <a name="rfc.section.4">4</a>  The "atom:feed" Element

<a name="rfc.section.4.p.1"></a>The "atom:feed" element is the document (i.e., top-level) element of the format described by this specification. Its children are a (potentially partial) representation of the state of the feed.

<a name="rfc.section.4.p.2"></a>The atom:feed element MAY contain any namespace-qualified [[W3C.REC-xml-names-19990114]](#W3C.REC-xml-names-19990114 "Namespaces in XML") elements as children. Ordering of the element children of atom:feed element MUST NOT be considered significant.

<a name="rfc.section.4.p.3"></a>The following attributes and child elements are defined by this specification (note that it requires the presence of some of these elements):

## <a name="rfc.section.4.1">4.1</a>  "version" Attribute

<a name="rfc.section.4.1.p.1"></a>atom:feed elements MUST have a "version" attribute whose content indicates the version of the Atom specification that the construct conforms to.

<a name="rfc.section.4.1.p.2"></a>The version identifier for this specification is "0.3".

## <a name="rfc.section.4.2">4.2</a>  "xml:lang" Attribute

<a name="rfc.section.4.2.p.1"></a>atom:feed elements SHOULD have an "xml:lang" attribute whose content indicates the default natural language of the feed. The content of this attribute element MUST be a registered language tag [[RFC3066]](#RFC3066 "Tags for the Identification of Languages").

## <a name="rfc.section.4.3">4.3</a>  "atom:title" Element

<a name="rfc.section.4.3.p.1"></a>The "atom:title" element is a Content construct that conveys a human-readable title for the feed. atom:feed elements MUST contain exactly one atom:title element. If the feed describes a Web resource, its content SHOULD be the same as that resource's title.

## <a name="rfc.section.4.4">4.4</a>  "atom:link" Element

<a name="rfc.section.4.4.p.1"></a>The "atom:link" element is a Link construct that conveys a URI associated with the feed. The nature of the relationship as well as the link itself is determined by the element's content.

<a name="rfc.section.4.4.p.2"></a>atom:feed elements MUST contain at least one atom:link element with a rel attribute value of "alternate".

<a name="rfc.section.4.4.p.3"></a>atom:feed elements MUST NOT contain more than one atom:link element with a rel attribute value of "alternate" that has the same type attribute value.

<a name="rfc.section.4.4.p.4"></a>atom:feed elements MAY contain additional atom:link elements beyond those described above.

## <a name="rfc.section.4.5">4.5</a>  "atom:author" Element

<a name="rfc.section.4.5.p.1"></a>The "atom:author" element is a Person construct that indicates the default author of the feed. atom:feed elements MUST contain exactly one atom:author element, UNLESS all of the atom:feed element's child atom:entry elements contain an atom:author element. atom:feed elements MUST NOT contain more than one atom:author element.

<a name="rfc.section.4.5.p.2"></a>[[explain inheritence]]

## <a name="rfc.section.4.6">4.6</a>  "atom:contributor" Element

<a name="rfc.section.4.6.p.1"></a>The "atom:contributor" element is a Person construct that indicates a person or other entity who contributes to the feed. atom:feed elements MAY contain one or more atom:contributor elements.

## <a name="rfc.section.4.7">4.7</a>  "atom:tagline" Element

<a name="rfc.section.4.7.p.1"></a>The "atom:tagline" element is a Content construct that conveys a human-readable description or tagline for the feed. atom:feed elements MAY contain an atom:tagline element, but MUST NOT contain more than one.

## <a name="rfc.section.4.8">4.8</a>  "atom:id" Element

<a name="rfc.section.4.8.p.1"></a>The "atom:id" element's content conveys a permanent, globally unique identifier for the feed. It MUST NOT change over time, even if the feed is relocated. atom:feed elements MAY contain an atom:id element, but MUST NOT contain more than one. The content of this element, when present, MUST be a URI.

## <a name="rfc.section.4.9">4.9</a>  "atom:generator" Element

<a name="rfc.section.4.9.p.1"></a>The "atom:generator" element's content indentifies the software agent used to generate the feed, for debugging and other purposes. atom:feed elements MAY contain an atom:generator element, but MUST NOT contain more than one.

<a name="rfc.section.4.9.p.2"></a>The content of this element, when present, MUST be a string that is a human-readable name for the generating agent.

<a name="rfc.section.4.9.p.3"></a>The atom:generator element MAY have a "url" attribute whose value MUST be a URI. When dereferenced, that URI SHOULD produce a representation that is relevant to that agent.

<a name="rfc.section.4.9.p.4"></a>The atom:generator element MAY have a "version" attribute that indicates the version of the generating agent. When present, its value MUST be a string.

## <a name="rfc.section.4.10">4.10</a>  "atom:copyright" Element

<a name="rfc.section.4.10.p.1"></a>The "atom:copyright" element is Content construct that conveys a human-readable copyright statement for the feed. atom:feed elements MAY contain an atom:copyright element, but MUST NOT contain more than one.

<a name="rfc.section.4.10.p.2"></a>The atom:copyright element SHOULD NOT be used to convey machine-readable licensing information.

## <a name="rfc.section.4.11">4.11</a>  "atom:info" Element

<a name="rfc.section.4.11.p.1"></a>The "atom:info" element is a Content construct that conveys a human-readable explanation of the feed format itself. atom:feed elements MAY contain an atom:info element, but MUST NOT contain more than one.

<a name="rfc.section.4.11.p.2"></a>The atom:info element SHOULD NOT considered meaningful by processors; it is a convenience to publishers in certain situations.

## <a name="rfc.section.4.12">4.12</a>  "atom:modified" Element

<a name="rfc.section.4.12.p.1"></a>The "atom:modified" element is a Date construct that indicates the time when the state of the feed was last modified, including any changes to entries therein. atom:feed elements MUST contain exactly one atom:modified element.

<a name="rfc.section.4.12.p.2"></a>The content of an atom:modified element SHOULD have a time zone whose value MUST be "UTC".

## <a name="rfc.section.4.13">4.13</a>  "atom:entry" Element

<a name="rfc.section.4.13.p.1"></a>The "atom:entry" element's represents an individual entry that is contained by the feed. atom:feed elements MAY contain one or more atom:entry elements.

<a name="rfc.section.4.13.p.2"></a>The atom:entry element MAY contain any namespace-qualified [[W3C.REC-xml-names-19990114]](#W3C.REC-xml-names-19990114 "Namespaces in XML") elements as children. Ordering of the element children of atom:entry element MUST NOT be considered significant.

<a name="rfc.section.4.13.p.3"></a>The following child elements are defined by this specification (note that it requires the presence of some of these elements):

### <a name="rfc.section.4.13.1">4.13.1</a>  "atom:title" Element

<a name="rfc.section.4.13.1.p.1"></a>The "atom:title" element is a Content construct that conveys a human-readable title for the entry. atom:entry elements MUST have exactly one "atom:title" element. If an entry describes a Web resource, its content SHOULD be the same as that resource's title.

### <a name="rfc.section.4.13.2">4.13.2</a>  "atom:link" Element

<a name="rfc.section.4.13.2.p.1"></a>The "atom:link" element is a Link construct that conveys a URI associated with the entry. The nature of the relationship as well as the link itself is determined by the element's content.

<a name="rfc.section.4.13.2.p.2"></a>atom:entry elements MUST contain at least one atom:link element with a rel attribute value of "alternate".

<a name="rfc.section.4.13.2.p.3"></a>atom:entry elements MUST NOT contain more than one atom:link element with a rel attribute value of "alternate" that has the same type attribute value.

<a name="rfc.section.4.13.2.p.4"></a>atom:entry elements MAY contain additional atom:link elements beyond those described above.

### <a name="rfc.section.4.13.3">4.13.3</a>  "atom:author" Element

<a name="rfc.section.4.13.3.p.1"></a>The "atom:author" element is a Person construct that indicates the default author of the entry. atom:entry elements MUST contain exactly one atom:author element, UNLESS the atom:feed element containing them contains an atom:author element itself. atom:entry elements MUST NOT contain more than one atom:author element.

<a name="rfc.section.4.13.3.p.2"></a>[[explain inheritence]]

### <a name="rfc.section.4.13.4">4.13.4</a>  "atom:contributor" Element

<a name="rfc.section.4.13.4.p.1"></a>The "atom:contributor" element is a Person construct that indicates a person or other entity who contributes to the entry. atom:entry elements MAY contain one or more atom:contributor elements.

### <a name="rfc.section.4.13.5">4.13.5</a>  "atom:id" Element

<a name="rfc.section.4.13.5.p.1"></a>The "atom:id" element's content conveys a permanent, globally unique identifier for the entry. It MUST NOT change over time, even if other representations of the entry (such as a web representation pointed to by the entry's atom:link element) are relocated. If the same entry is syndicated in two atom:feeds published by the same entity, the entry's atom:id MUST be the same in both feeds.

### <a name="rfc.section.4.13.6">4.13.6</a>  "atom:modified" Element

<a name="rfc.section.4.13.6.p.1"></a>The "atom:modified" element is a Date construct that indicates the time that the entry was last modified. atom:entry elements MUST contain an atom:modified element, but MUST NOT contain more than one.

<a name="rfc.section.4.13.6.p.2"></a>The content of an atom:modified element MUST have a time zone whose value SHOULD be "UTC".

### <a name="rfc.section.4.13.7">4.13.7</a>  "atom:issued" Element

<a name="rfc.section.4.13.7.p.1"></a>The "atom:issued" element is a Date construct that indicates the time that the entry was issued. atom:entry elements MUST contain an atom:issued element, but MUST NOT contain more than one.

<a name="rfc.section.4.13.7.p.2"></a>The content of an atom:issued element MAY omit a time zone.

### <a name="rfc.section.4.13.8">4.13.8</a>  "atom:created" Element

<a name="rfc.section.4.13.8.p.1"></a>The "atom:created" element is a Date construct that indicates the time that the entry was created. atom:entry elements MAY contain an atom:created element, but MUST NOT contain more than one.

<a name="rfc.section.4.13.8.p.2"></a>The content of an atom:created element MUST have a time zone whose value SHOULD be "UTC".

<a name="rfc.section.4.13.8.p.3"></a>If atom:created is not present, its content MUST considered to be the same as that of atom:modified.

### <a name="rfc.section.4.13.9">4.13.9</a>  "atom:summary" Element

<a name="rfc.section.4.13.9.p.1"></a>The "atom:summary" element is a Content construct that conveys a short summary, abstract or excerpt of the entry. atom:entry elements MAY contain an atom:created element, but MUST NOT contain more than one.

### <a name="rfc.section.4.13.10">4.13.10</a>  "atom:content" Element

<a name="rfc.section.4.13.10.p.1"></a>The "atom:content" element is a Content construct that conveys the content of the entry. atom:entry elements MAY contain one or more atom:content elements.

<a name="rfc.section.4.13.10.p.2"></a>If @type="multipart/alternative", @mode MUST NOT be specified, and content element MUST contain 1 or more content elements. These content elements MUST NOT specify @type="multipart/alternative" (i.e. only one level of nesting is allowed). Consumers SHOULD look at all alternative content elements and determine which one is most suitable, based on which @type and @mode the consumer supports, and preferences specified by the end user (if any). Consumers SHOULD NOT render more than one content alternative.

* * *

| [** TOC **](#rfc.toc) |

# <a name="rfc.section.5">5</a>  Managing Feed State

<a name="rfc.section.5.p.1"></a>[[ talk about what it means to keep a view of a feed ]]

* * *

| [** TOC **](#rfc.toc) |

# <a name="rfc.section.6">6</a>  Embedding Atom in Other Formats

<a name="rfc.section.6.p.1"></a>[[ ... ]]

* * *

| [** TOC **](#rfc.toc) |

# <a name="rfc.section.7">7</a>  Extending Atom

<a name="rfc.section.7.p.1"></a>[[ ... ]]

* * *

| [** TOC **](#rfc.toc) |

# <a name="rfc.section.8">8</a>  IANA Considerations

<a name="rfc.section.8.p.1"></a>The Atom format, when serialized as XML 1.0, can be identified with the following media type:

<a name="rfc.section.8.p.2"></a>

<dl>

<dt style="margin-top: .5em">MIME media type name:</dt>

<dd>application</dd>

<dt style="margin-top: .5em">MIME subtype name:</dt>

<dd>atom+xml</dd>

<dt style="margin-top: .5em">Mandatory parameters:</dt>

<dd>None.</dd>

<dt style="margin-top: .5em">Optional parameters:</dt>

<dd>

<dl>

<dt style="margin-top: .5em">"charset":</dt>

<dd>This parameter has identical semantics to the charset parameter of the "application/xml" media type as specified in RFC 3023 [[RFC3023]](#RFC3023 "XML Media Types"). [[RFC3023]](#RFC3023 "XML Media Types").</dd>

</dl>

</dd>

<dt style="margin-top: .5em">Encoding considerations:</dt>

<dd>Identical to those of "application/xml" as described in RFC 3023 [[RFC3023]](#RFC3023 "XML Media Types"), section 3.2.</dd>

<dt style="margin-top: .5em">Security considerations:</dt>

<dd>As defined in this specification. [[update upon publication]]</dd>

<dd>In addition, as this media type uses the "+xml" convention, it shares the same security considerations as described in RFC 3023 [[RFC3023]](#RFC3023 "XML Media Types"), section 10.</dd>

<dt style="margin-top: .5em">Interoperability considerations:</dt>

<dd>There are no known interoperability issues.</dd>

<dt style="margin-top: .5em">Published specification:</dt>

<dd>This specification. [[update upon publication]]</dd>

<dt style="margin-top: .5em">Applications which use this media type:</dt>

<dd>No known applications currently use this media type.</dd>

</dl>

<a name="rfc.section.8.p.3"></a>Additional information:

<a name="rfc.section.8.p.4"></a>

<dl>

<dt style="margin-top: .5em">Magic number(s):</dt>

<dd>As specified for "application/xml" in RFC 3023 [[RFC3023]](#RFC3023 "XML Media Types"), section 3.2.</dd>

<dt style="margin-top: .5em">File extension:</dt>

<dd>.atom</dd>

<dt style="margin-top: .5em">Fragment identifiers:</dt>

<dd>As specified for "application/xml" in RFC 3023 [[RFC3023]](#RFC3023 "XML Media Types"), section 5.</dd>

<dt style="margin-top: .5em">Base URI:</dt>

<dd>As specified in RFC 3023 [[RFC3023]](#RFC3023 "XML Media Types"), section 6.</dd>

<dt style="margin-top: .5em">Macintosh File Type code:</dt>

<dd>TEXT</dd>

<dt style="margin-top: .5em">Person and email address to contact for further information:</dt>

<dd>Mark Nottingham <mnot@pobox.com></dd>

<dt style="margin-top: .5em">Intended usage:</dt>

<dd>COMMON</dd>

<dt style="margin-top: .5em">Author/Change controller:</dt>

<dd>This specification's author(s). [[update upon publication]]</dd>

</dl>

* * *

| [** TOC **](#rfc.toc) |

# <a name="rfc.section.9">9</a>  Security Considerations

<a name="rfc.section.9.p.1"></a>[[ this is required ]]

* * *

| [** TOC **](#rfc.toc) |

# <a name="rfc.references">References</a>

| **<a name="RFC2045">[RFC2045]</a>** | [Freed, N.](http://web.archive.org/web/20060811235523/mailto:ned@innosoft.com "Innosoft International, Inc.") and [Borenstein, N.S.](http://web.archive.org/web/20060811235523/mailto:nsb@nsb.fv.com "First Virtual Holdings"), "[Multipurpose Internet Mail Extensions (MIME) Part One: Format of Internet Message Bodies](http://web.archive.org/web/20060811235523/http://www.ietf.org/rfc/rfc2045.txt)", RFC 2045, November 1996. |
| **<a name="RFC2119">[RFC2119]</a>** | [Bradner, S.](http://web.archive.org/web/20060811235523/mailto:sob@harvard.edu "Harvard University"), "[Key words for use in RFCs to Indicate Requirement Levels](http://web.archive.org/web/20060811235523/http://www.ietf.org/rfc/rfc2119.txt)", BCP 14, RFC 2119, March 1997. |
| **<a name="RFC2396">[RFC2396]</a>** | [Berners-Lee, T.](http://web.archive.org/web/20060811235523/mailto:timbl@w3.org "World Wide Web Consortium"), [Fielding, R.T.](http://web.archive.org/web/20060811235523/mailto:fielding@ics.uci.edu "Department of Information and Computer Science") and [Masinter, L.](http://web.archive.org/web/20060811235523/mailto:masinter@parc.xerox.com "Xerox PARC"), "[Uniform Resource Identifiers (URI): Generic Syntax](http://web.archive.org/web/20060811235523/http://www.ietf.org/rfc/rfc2396.txt)", RFC 2396, August 1998. |
| **<a name="RFC2822">[RFC2822]</a>** | Resnick, P., "[Internet Message Format](http://web.archive.org/web/20060811235523/http://www.ietf.org/rfc/rfc2822.txt)", RFC 2822, April 2001. |
| **<a name="RFC3023">[RFC3023]</a>** | Murata, M., St. Laurent, S. and Kohn, D., "[XML Media Types](http://web.archive.org/web/20060811235523/http://www.ietf.org/rfc/rfc3023.txt)", RFC 3023, January 2001. |
| **<a name="RFC3066">[RFC3066]</a>** | Alvestrand, H., "[Tags for the Identification of Languages](http://web.archive.org/web/20060811235523/http://www.ietf.org/rfc/rfc3066.txt)", BCP 47, RFC 3066, January 2001. |
| **<a name="W3C.NOTE-datetime-19980827">[W3C.NOTE-datetime-19980827]</a>** | Wolf, M and Wicksteed, C, "Date and Time Formats", W3C NOTE NOTE-datetime-19980827, August 1998. |
| **<a name="W3C.REC-xml-infoset-20011024">[W3C.REC-xml-infoset-20011024]</a>** | Cowan, J and Tobin, R, "XML Information Set", W3C REC REC-xml-infoset-20011024, October 2001. |
| **<a name="W3C.REC-xml-names-19990114">[W3C.REC-xml-names-19990114]</a>** | Bray, T, Hollander, D and Layman, A, "Namespaces in XML", W3C REC REC-xml-names-19990114, January 1999. |
| **<a name="W3C.REC-xmlbase-20010627">[W3C.REC-xmlbase-20010627]</a>** | Marsh, J, "XML Base", W3C REC REC-xmlbase-20010627, June 2001. |

* * *

| [** TOC **](#rfc.toc) |

<a name="rfc.authors">

# Author's Address

</a>

 Mark Nottingham |
| **EMail: ** | [mnot@pobox.com](http://web.archive.org/web/20060811235523/mailto:mnot@pobox.com) |
| **URI: ** | [http://www.mnot.net/](http://web.archive.org/web/20060811235523/http://www.mnot.net/) |

* * *

| [** TOC **](#rfc.toc) |

# <a name="rfc.section.A">A</a>  Contributors

<a name="rfc.section.A.p.1"></a>The following people contributed to this specification's content: Tim Bray, Mark Pilgrim, and Sam Ruby. The content and concepts within are a product of the Atom community.

* * *

| [** TOC **](#rfc.toc) |

# <a name="rfc.section.B">B</a>  Revision History

<a name="rfc.section.B.p.1"></a>

<dl>

<dt style="margin-top: .5em">2003-12-12 (-02):</dt>

<dd>Fixed several typos, clarified some langauge.</dd>

<dd>Reference to RFC3066 for language tags.</dd>

<dd>Explained purpose, clarified requirements of atom:info.</dd>

<dd>Relaxed requirements for atom:issued date.</dd>

<dd>Added reference to API spec.</dd>

<dd>Added example.</dd>

<dd>Expanded upon Atom's use of XML (now "Atom Documents").</dd>

<dd>Expanded upon notational conventions.</dd>

<dd>Added xml:base requirements to atom:author, atom:link.</dd>

<dd>Adjusted time zone requirements for dates.</dd>

<dd>rel attribute values are constrained to those listed in the Atom API.</dd>

<dt style="margin-top: .5em">2003-12-11 (-01):</dt>

<dd>New format for atom:generator.</dd>

<dd>New format for atom:link.</dd>

<dd>Added atom:info</dd>

<dd>Many elements are now Content constructs.</dd>

<dd>Made it explicit that ordering in containers isn't significant.</dd>

<dd>Added references.</dd>

<dd>Added media type registration template.</dd>

<dd>Reorganization.</dd>

</dl>