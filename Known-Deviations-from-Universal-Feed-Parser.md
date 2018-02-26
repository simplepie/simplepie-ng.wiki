[Universal Feed Parser](https://pythonhosted.org/feedparser/) was, for many years, the gold standard for feed parsers across all languages. Originally developed by Mark Pilgrim (before his [infosuicide](https://www.hanselman.com/blog/410GoneThoughtsOnMarkDiveintomarkPilgrimsAndWhysInfosuicides.aspx)), _Universal Feed Parser_ was stunning in that it claimed to have over 3000 assertions!

These tests have been integrated into the SimplePie NG test suite, and in many cases, we have followed _Universal Feed Parser’s_ lead by passing the majority of its tests. But there are a few cases where I believe that Mark Pilgrim was wrong, or _Universal Feed Parser’s_ functionality is not something that I have chosen not to match.

### “Q&A”

In the _Universal Feed Parser_ test suite, there is a test called [qna.xml](https://github.com/kurtmckee/feedparser/blob/develop/tests/wellformed/atom10/qna.xml) which asserts that _HTML_ content of `Q&amp;A` should remain `Q&amp;A`. This, however, is inconsistent with all of the other tests which assert that `Q&amp;A` in an _HTML_ context becomes `Q&A`.

[Our tests](https://github.com/simplepie/simplepie-ng/blob/master/tests/Integration/WellFormed/Atom10/FeedMiscTest.php#L33-L43) reflect that `Q&amp;A` in an _HTML_ or _XHTML_ context becomes `Q&A`.

### Underscores in locales

In the _Universal Feed Parser_ test suite, there are two tests called [feed_xml_lang_underscore.xml](https://github.com/kurtmckee/feedparser/blob/develop/tests/wellformed/lang/feed_xml_lang_underscore.xml) and [entry_content_xml_lang_underscore.xml](https://github.com/kurtmckee/feedparser/blob/develop/tests/wellformed/lang/entry_content_xml_lang_underscore.xml) which assert that if compound locale names ([BCP 47](https://tools.ietf.org/html/bcp47)) are joined with an underscore (e.g., `en_US`, `fr_CA`), that character should be converted to a hyphen (e.g., `en-US`, `fr-CA`).

Due to the differences in implementation between XML _elements_ and XML _attributes_ in SimplePie NG, the overhead of such a change is _just enough_ that inadvertent bugs could be caused by attempting to make these adjustments. As such, we do not reformat the locale identifiers.