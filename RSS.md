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

* `<title>`
* `<link>`
* `<language>en-us</language>`
* `<copyright>`
* `<itunes:subtitle>`
* `<itunes:author>`
* `<itunes:summary>`
* `<description>`
* Itunes Owner - Name/E-mail (see below)
* `<itunes:image href="http://example.com/podcasts/everything/AllAboutEverything.jpg" />`
* `<itunes:category>`
```
<itunes:owner>
  <itunes:name>John Doe</itunes:name>
  <itunes:email>john.doe@example.com</itunes:email>
</itunes:owner>
```