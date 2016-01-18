## RSS Feed Fields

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
Channel Category(s)  | `<itunes:category>`

```
<itunes:owner>
  <itunes:name>John Doe</itunes:name>
  <itunes:email>john.doe@example.com</itunes:email>
</itunes:owner>
```

### `<item>`

Feed Setting             | XML Tag
------------------------ | ------------------------
Item Title               | `<title>`
Item Author              | `<itunes:author>`
Item Subtitle            | `<itunes:subtitle>`
Item Summary (Formatted) | `<itunes:summary><![CDATA[*]]</itunes:summary>`
Item Image               | `<itunes:image href="#" />`
Item Enclosure URL       | `<enclosure url="http://example.com/podcasts/everything/AllAboutEverythingEpisode3.m4a" length="8727310" type="audio/x-m4a" />`
Item GUID                | `<guid>http://example.com/podcasts/archive/aae20140615.m4a</guid>`
Item Publish Date        | `<pubDate>Wed, 15 Jun 2014 19:00:00 GMT</pubDate>`
Item Duration        | `<itunes:duration>7:04</itunes:duration>`

```
enclosure url="http://example.com/AllAboutEverythingEpisode3.m4a"
length="8727310"
type="audio/x-m4a"
```