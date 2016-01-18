## RSS Feed Fields

Feed Setting     | XML Tag
---------------- | ----------------
Title       | `<title>`
Source URL  | `<link>`
Language | `<language>en-us</language>`
Copyright  | `<copyright>`
Subtitle  | `<itunes:subtitle>`
Author  | `<itunes:author>`
Summary | `<itunes:summary>`
Description  | `<description>`
Owner Name  | `<itunes:name>` (child of `<itunes:owner>`)
Owner Email  | `<itunes:email>` (child of `<itunes:owner>`)
Feed Image  | `<itunes:image href="#" />`
Category(s)  | `<itunes:category>`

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