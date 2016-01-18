## RSS Feed Fields

Feed Setting     | XML Tag
---------------- | ----------------
Title       | `<title>`
Source URL  | `<link>`
Feed *  | `<language>`
Feed *  | `<copyright>`
Feed *  | `<itunes:subtitle>`
Feed *  | `<itunes:author>`
Feed *  | `<itunes:summary>`
Description  | `<description>`
Feed *  | `<itunes:name>` (child of `<itunes:owner>`)
Feed *  | `<itunes:email>` (child of `<itunes:owner>`)
Feed *  | `<itunes:image href="#" />`
Feed *  | `<itunes:category>`

### `<channel>`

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