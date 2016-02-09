**Useage Notes:**
* For keys _prefixed_ with _`_options`_, use `get_option('$key')`
* Otherwise use `get_post_meta($id, '$key', true);`

### Plugin Options

* JW Key: `options_jw_platform_api_key `
* JW Secret: `options_jw_platform_api_secret `
* Radio Page Template Override Enable/Disable: `radio_page_toggle `
* Stations Layout Format: `options_stations_layout`
* Enable Segment Thumbnail/Image Field: `options_segment_thumbnail_image_field `

### Channel Settings
```
options_podcasts_channel_title
options_podcasts_channel_author
options_podcasts_channel_image
options_podcasts_channel_summary
options_podcasts_channel_category
options_podcasts_channel_link
options_podcasts_channel_explicit
options_podcasts_channel_keywords
options_podcasts_channel_owner_e-mail
```

### Podcasts & Segment 1-3 Meta
* Episode Number: `podcast_episode_number `
```
segment_1_key
segment_1_title
segment_1_duration
segment_1_size
segment_1_title
segment_1_description
segment_1_link
segment_1_postid
segment_1_image
```

### Stations Meta

**Station Type:**
```php
$station_type = get_the_terms( $id, 'station_type');
# Sanity check to ensure array is populated, prevents parse syntax error.
if ( $station_type ){ $station_type = $station_type['0']->name; }
```

**Station State:**
```php
$station_state = get_the_terms( $id, 'station_state');
# Sanity check to ensure array is populated, prevents parse syntax error.
if ( $station_state ){ $station_state = $station_state['0']->name; }
```

```
station_location
station_name
station_website
station_day
station_time
station_ampm
station_streaming_link
station_notes
station_address
station_places_id
```

### Radio Page
* The contact form is stored & retrieved in the post content for the page. (Necessary for Jetpack functionality)
```
options_upcoming_shows
options_norad_header_description
options_norad_upcoming_shows_header
options_norad_upcoming_shows_footnote
options_norad_stations_tagline
options_norad_stations_announcements
options_norad_stations_footnote
options_norad_radio_contact
options_norad_radio_page_footnote
```