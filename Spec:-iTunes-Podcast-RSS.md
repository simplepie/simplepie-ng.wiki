# [RSS tags for Podcasts Connect](https://help.apple.com/itc/podcasts_connect/#/itcb54353390)

_Updated: WWDC 2017_

Podcasts Connect accepts [RSS 2.0](http://cyber.law.harvard.edu/rss/rss.html) tags as well as some additional tags specific to the <span class="GlossaryTerm">[iTunes Store](#/itc3c2c3f99f)</span>. Additional tags are not required, but are recommended for possible feature placement on the iTunes Store and Podcasts.

When you use tags specific to the iTunes Store, you must add the following namespace declaration as the second line in your XML: `<rss xmlns:itunes="http://www.itunes.com/dtds/podcast-1.0.dtd" version="2.0">`. The namespace declaration points to a document that defines the iTunes Store tags. Without this declaration, Podcasts Connect ignores all tags specific to the iTunes Store. The namespace definition is case sensitive, and must be entered as shown.

For text encoding, use plain text UTF-8 encoding for your feed (no markup or HTML). Tag values are limited to 255 characters, except for `<itunes:summary>`, which can be up to 4000 characters. Don’t add leading or trailing spaces to your values. Enclose all portions of your XML that contain embedded links in a CDATA section to prevent formatting issues, and to ensure proper link functionality. For example: `<itunes:summary><![CDATA[<a href="http://www.apple.com">Apple</a>]]></itunes:summary>`.

The following table lists the RSS tags for Podcasts Connect and shows which tags apply at the `<channel>` level (which relate to the <span class="GlossaryTerm">[podcast](#/itc4ed406ddb)</span> as a whole), which tags apply to individual `<item>` tags (which are specific to a given <span class="GlossaryTerm">[episode](#/itca322a0a75)</span>), and where the tag contents appear on the iTunes Store.

| 

Tag

 | 

Usage

 | 

<channel> / <item>

 | 

Location

 |
| --- | --- | --- | --- |
| 

<enclosure>

 | 

The `<enclosure>` tag has three attributes: URL, length, and type:

*   URL. The URL attribute points to your podcast content. The file extension specified within the URL attribute determines whether or note content appears in the podcast directory. Supported file formats include M4A, MP3, MOV, MP4, M4V, PDF, and EPUB.

*   Length. The length attribute is the file size in bytes. You can find this information in the properties of your podcast file (on a Mac, choose File > Get Info and refer to the size row).

*   Type. The type attribute provides the correct category for the type of file you are using. The type values for the supported file formats are: audio/x-m4a, audio/mpeg, video/quicktime, video/mp4, video/x-m4v, application/pdf, and document/x-epub.

<div class="CodeLines">`<enclosure url="http://example.com/podcasts/everything/AllAboutEverythingEpisode2.mp3" length="5650889" type="audio/mpeg"/>`</div>

 | 

n/a

 |
| 

<guid>

 | 

Every `<item>` tag (episode) should have a permanent, case-sensitive <span class="GlossaryTerm">[globally unique identifier (GUID)](#/itc5e66a7048)</span>. When you add episodes to your <span class="GlossaryTerm">[RSS feed](#/itcadbcdbe3d)</span>, GUIDs are compared in case-sensitive fashion to determine which episodes are new. If you don’t add the GUID for an episode, the episode URL is used instead.

Assign the GUID to an episode only once and never change it. Assigning new GUIDs to existing episodes can cause issues with your podcast’s listing and chart placement in the iTunes Store.

 | 

n/a

 |
| 

<title>

 | 

Pay close attention to the title at the `<channel>` and `<item`> level of your podcast feed. The iTunes Store uses these fields for search. The metadata for your podcast, along with your cover art, is your product packaging and can affect whether your podcast shows up in relevant searches, and how likely users are to subscribe to it.

Make your title specific. A podcast titled _Our Community Bulletin_ is too vague to attract many subscribers, no matter how compelling the content.

 | 

Y / Y

 | 

Name column

 |
| 

<link>

 | 

<div class="CodeLines">`<link>http://www.example.com/podcasts/everything/index.html</link>`</div>

 | 

Y / N

 | 

Website link under podcast details

 |
| 

<copyright>

 | 

<div class="CodeLines">`<copyright>&#x2117; &amp; &#xA9; 2014 John Doe &amp; Family</copyright>`</div>

 | 

Y / N

 | 

Visible under podcast details

 |
| 

<pubDate>

 | 

The `<pubDate>` tag specifies the date and time when an episode was released. Format the content using the [RFC 2822](http://www.faqs.org/rfcs/rfc2822.html) specifications. For example: `Wed, 15 Jun 2014 19:00:00 GMT`.

 | 

N / Y

 | 

Released column

 |
| 

<itunes:author>

 | 

The content you specify in the `<itunes:author>` tag appears in the Artist column on the iTunes Store. If the tag is not present, the iTunes Store uses the contents of the `<author>` tag. If `<itunes:author>` is not present at the RSS feed level, the iTunes Store uses the contents of the `<managingEditor>` tag.

 | 

Y / Y

 | 

Visible under podcast title and in iTunes Store browse

 |
| 

<itunes:block>

 | 

Specifying the `<itunes:block>` tag with a `Yes` value in:

*   A `<channel>` tag (podcast), prevents the entire podcast from appearing on the iTunes Store podcast directory

*   An `<item>` tag (episode), prevents that episode from appearing on the iTunes Store podcast directory

For example, you might want to block a specific episode if you know that its content would otherwise cause the entire podcast to be removed from the iTunes Store. Specifying any value other than `Yes` has no effect.

 | 

Y / Y

 | 

n/a

 |
| 

<itunes:category>

 | 

Users can browse podcast subject categories in the iTunes Store by choosing a category from the Podcasts pop-up menu in the navigation bar. Use the `<itunes:category>` tag to specify the browsing category for your podcast.

You can also define a subcategory if one is available within your category. Although you can specify more than one category and subcategory in your feed, the iTunes Store only recognizes the first category and subcategory. For a complete list of categories and subcategories, see [Podcasts Connect categories](#/itc9267a2f12).

<div class="Alert">

**Note:** When specifying categories and subcategories, be sure to properly escape ampersands:

</div>

Single category:

<div class="CodeLines">`<itunes:category text="Music" />`</div>

Category with ampersand:

<div class="CodeLines">`<itunes:category text="TV &amp; Film" />`</div>

Category with subcategory:

<div class="CodeLines">`<itunes:category text="Society &amp; Culture">``<itunes:category text="History" />``</itunes:category>`</div>

Multiple categories:

<div class="CodeLines">`<itunes:category text="Society &amp; Culture">``<itunes:category text="History" />``</itunes:category>``<itunes:category text="Technology">``<itunes:category text="Gadgets" />``</itunes:category>`</div>

 | 

Y / N

 | 

Visible under podcast details and in iTunes Store browse

 |
| 

<itunes:image>

 | 

Specify your podcast artwork using the `<a href>` attribute in the`<itunes:image>` tag. If you do not specify the `<itunes:image>` tag, the iTunes Store uses the content specified in the RSS feed image tag and Apple does not consider your podcast for feature placement on the iTunes Store or Podcasts.

Depending on their device, subscribers see your podcast artwork in varying sizes. Therefore, make sure your design is effective at both its original size and at thumbnail size. Apple recommends including a title, brand, or source name as part of your podcast artwork. For examples of podcast artwork, see the [Top Podcasts](https://itunes.apple.com/WebObjects/MZStore.woa/wa/viewTop?genreId=26&id=33&popId=3). To avoid technical issues when you update your podcast artwork, be sure to:

*   Change the artwork file name and URL at the same time

*   Verify the web server hosting your artwork allows HTTP head requests

The `<itunes:image>` tag is also supported at the `<item>` (episode) level. For best results, Apple recommends embedding the same artwork within the metadata for that episode’s media file prior to uploading to your host server; using Garageband or another content-creation tool to edit your media file if needed.

<div class="Alert">

**Note:** Artwork must be a minimum size of 1400 x 1400 pixels and a maximum size of 3000 x 3000 pixels, in JPEG or PNG format, 72 dpi, with appropriate file extensions (.jpg, .png), and in the RGB colorspace. These requirements are different from the standard RSS image tag specifications.

</div>

 | 

Y / Y

 | 

Visible in the same location as the album art

 |
| 

<itunes:duration>

 | 

The content you specify in the `<itunes:duration>` tag appears in the Time column in the List View on the iTunes Store.

Specify one of the following formats for the `<itunes:duration>` tag value:

*   HH:MM:SS

*   H:MM:SS

*   MM:SS

*   M:SS

Where H = hours, M = minutes, and S = seconds.

If you specify a single number as a value (without colons), the iTunes Store displays the value as seconds. If you specify one colon, the iTunes Store displays the number to the left as minutes and the number to the right as seconds. If you specify more then two colons, the iTunes Store ignores the numbers farthest to the right.

 | 

N / Y

 | 

Time column

 |
| 

<itunes:explicit>

 | 

The `<itunes:explicit>` tag indicates whether your podcast contains explicit material. You can specify the following values:

*   Yes | Explicit | True. If you specify `yes`, `explicit`, or `true`, indicating the presence of explicit content, the iTunes Store displays an <span class="GlossaryTerm">[Explicit](#/itcfafb6d665)</span> parental advisory graphic for your podcast.

*   Clean | No | False. If you specify `clean`, `no`, or `false`, indicating that none of your podcast episodes contain explicit language or adult content, the iTunes Store displays a <span class="GlossaryTerm">[Clean](#/itcb343e8058)</span> parental advisory graphic for your podcast.

<div class="Alert">

**Note:** Podcasts containing explicit material are not available in some iTunes Store territories.

</div>

 | 

Y / Y

 | 

Parental advisory graphic under podcast details or episode badge in Name column

 |
| 

<itunes:isClosedCaptioned>

 | 

Specifying the `<itunes:isClosedCaptioned>` tag with a `Yes` value indicates that the video podcast episode is embedded with closed captioning and the iTunes Store should display a closed-caption icon next to the corresponding episode. This tag is only supported at the `<item>` level (episode).

<div class="Alert">

**Note:** If you specify a value other than `Yes`, no closed-caption indicator appears.

</div>

 | 

N / Y

 | 

Closed caption graphic in Name column

 |
| 

<itunes:order>

 | 

Use the `<itunes:order>` tag to specify the number value in which you would like the episode to appear and override the default ordering of episodes on the iTunes Store.

For example, if you want an `<item>` to appear as the first episode of your podcast, specify the `<itunes:order>` tag with `1`. If conflicting order values are present in multiple episodes, the iTunes Store uses `<pubDate>`.

 | 

N / Y

 | 

n/a

 |
| 

<itunes:complete>

 | 

Specifying the `<itunes:complete>` tag with a `Yes` value indicates that a podcast is complete and you will not post any more episodes in the future. This tag is only supported at the `<channel>` level (podcast).

<div class="Alert">

**Note:** If you specify a value other than `Yes`, nothing happens.

</div>

 | 

Y / N

 | 

n/a

 |
| 

<itunes:new-feed-url>

 | 

Use the `<itunes:new-feed-url>` tag to manually change the URL where your podcast is located. This tag is only supported at a `<channel>`level (podcast).

<div class="CodeLines">`<itunes:new-feed-url>http://newlocation.com/example.rss</itunes:new-feed-url>`</div>

<div class="Alert">

**Note:** You should maintain your old feed until you have migrated your existing subscribers. For more information, see [Update your RSS feed URL](#/itca489031e0).

</div>

 | 

Y / N

 | 

Not visible, reports new feed URL to the iTunes Store

 |
| 

<itunes:owner>

 | 

Use the `<itunes:owner>` tag to specify contact information for the podcast owner. Include the email address of the owner in a nested `<itunes:email>` tag and the name of the owner in a nested `<itunes:name>` tag.

The `<itunes:owner>` tag information is for administrative communication about the podcast and is not displayed on the iTunes Store.

 | 

Y / N

 | 

Not visible, used for contact information only

 |
| 

<itunes:subtitle>

 | 

The content you specify in the `<itunes:subtitle>` tag appears in the Description column on the iTunes Store. For best results, choose a subtitle that is only a few words long.

 | 

Y / Y

 | 

Description column

 |
| 

<itunes:summary>

 | 

The content you specify in the `<itunes:summary>` tag appears on the iTunes Store page for your podcast. You can specify up to 4000 characters. The information also appears in a separate window if a users clicks the Information icon <span class="NoBreak">(![Information icon](en.lproj/../GlobalArt/icon-info.png))</span> in the Description column. If you do not specify a `<itunes:summary>` tag, the iTunes Store uses the information in the `<description>` tag.

 | 

Y / Y

 | 

Visible when users click the Information icon <span class="NoBreak">(![Information icon](en.lproj/../GlobalArt/icon-info.png))</span> in the Description column

 |
| 

<language>

 | 

Use the `<language>` tag to specify a language for your podcast.

Because the iTunes Store is available in territories around the world, it is critical to specify the language of a podcast. The iTunes Store only supports values from the [ISO 639](http://www.loc.gov/standards/iso639-2/php/code_list.php) list (two-letter language codes, with some possible modifiers, such as "en-us").

 |