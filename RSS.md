## RSS Feed Fields

**Feed Overview**
```
<?xml version="1.0" encoding="UTF-8"?>
  <rss xmlns:itunes="http://www.itunes.com/dtds/podcast-1.0.dtd" version="2.0">
    <channel>
      <item>
      </item>
  </channel>
</rss>
```

### `<channel>`

Feed Setting         | XML Tag
-------------------- | --------------------
Channel Title        | `<title>`
Channel Source URL   | `<link>`
Channel Language     | `<language>en-us</language>`
Channel Copyright    | `<copyright>`
Channel Subtitle     | `<itunes:subtitle>`
Channel Author       | `<itunes:author>`
Channel Summary      | `<itunes:summary>`
Channel Description  | `<description>`
Channel Owner Name   | `<itunes:name>` (child of `<itunes:owner>`)
Channel Owner Email  | `<itunes:email>` (child of `<itunes:owner>`)
Channel Feed Image   | `<itunes:image href="#" />`
Channel Category(s)* | `<itunes:category>`

**Owner**
```
<itunes:owner>
  <itunes:name>John Doe</itunes:name>
  <itunes:email>john.doe@example.com</itunes:email>
</itunes:owner>
```

**Categories**
```
<itunes:category text="Sports &amp; Recreation">
  <itunes:category text="Outdoor" />
</itunes:category>
```

### `<item>`

Feed Setting             | XML Tag
------------------------ | ------------------------
Item Title               | `<title>`
Item Author              | `<itunes:author>`
Item Subtitle            | `<itunes:subtitle>`
Item Summary (Formatted) | `<itunes:summary><![CDATA[*]]</itunes:summary>`
Item Image               | `<itunes:image href="#" />`
Item Enclosure URL       | `<enclosure url="http://example.com/AllAboutEverythingEpisode3.m4a" length="8727310" type="audio/x-m4a" />`
Item GUID*               | `<guid>http://example.com/podcasts/archive/aae20140615.m4a</guid>`
Item Publish Date        | `<pubDate>Wed, 15 Jun 2014 19:00:00 GMT</pubDate>`
Item Duration            | `<itunes:duration>7:04</itunes:duration>`

```
enclosure url="http://example.com/AllAboutEverythingEpisode3.m4a"
length="8727310"
type="audio/x-m4a"
```

**Example JW URL**
http://content.jwplatform.com/videos/0DSEmpK8.m4a

```php
echo '<enclosure url="http://content.jwplatform.com/videos/' . $key 
      . '.m4a" length="' . $duration . '" type="audio/x-m4a" />';
```

### Text Encoding
Use plain text UTF-8 encoding for your podcast feed (no markup or HTML, except as described below).

Tag values are limited to 255 characters, except for <itunes:summary>, which can be up to 4000 characters. Don’t add leading or trailing spaces to your values.

Enclose all portions of your XML that contain embedded links in a CDATA section to prevent formatting issues, and to ensure proper link functionality in the Podcasts app. For example:

`<itunes:summary><![CDATA[<a href=“http://www.apple.com”>Apple</a>]]></itunes:summary>`

### `<guid>`
Every <item> (episode) should have a permanent, case-sensitive GUID (Globally Unique Identifier). When you add episodes to your RSS podcast feed, GUIDs are compared in case-sensitive fashion to determine which episodes are new. If you don’t add the GUID for an episode, the episode URL will be used instead.

The GUID should be assigned to an episode only once and should never change. Assigning new GUIDs to existing episodes may cause issues with your podcast’s listing and chart placement in the iTunes Store.

### Reference:
* http://www.apple.com/itunes/podcasts/specs.html#rss
* http://search01.fccinteractive.com/solr/jwplayer_data_shard1_replica1/select?q=media_key:DzF4eWAf&start=0&rows=5&wt=json&indent=true&sort=date+desc
* http://apidocs.jwplayer.com/
* http://content.jwplatform.com/feeds/DzF4eWAf.rss
* http://content.jwplatform.com/feeds/DzF4eWAf.json