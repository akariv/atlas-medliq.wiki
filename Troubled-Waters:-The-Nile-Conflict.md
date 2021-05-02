This is a map presenting a set of audio clips from different speakers, each with its own corresponding map views and custom map graphics.

You can find it here: https://medliq.art/troubled-waters-the-nile-conflict

Here you will learn how to:
* [How to add Content to this map](#how-to-add-content-to-this-map)
* [How to create a new instance of this map](#how-to-create-a-new-instance-of-this-map)
* [How to create a new project based on this map's code](#how-to-create-a-new-project-based-on-this-maps-code)

# How to add content to this map
This map does is provided as a one-of content and does not allow for additional edits. Please consider creating a new instance of the map inspired by this one.

# How to create a new instance of this map

## Duplicate the project
@akariv

## Duplicate the DB
@akariv

## Conect the two
@akariv

## Tables structure:
The data that feeds this map is structured through a set of tables we will describe below:

### Segment
Each audio clip is timed and associated to a speaker and to timestamps

Review it here: https://airtable.com/shrVWT1igCOxlXSSk

Each item should include:
- Title* - use this for your reference
- name* - used as ID for code
- interviewee* - from the [Interviewees](#Interviewees) table
- audio_timestamps* - timestamped moments in the clip from the [AudioTimestamps](#AudioTimestamps) table
- audio_editing - experimental feature, not documented at this point.
- audio* - upload MP3 file here
- duration - filled automatically
- audio_s3url - link to external hosting

### Interviewees
Bios and details for each speaker

Review it here: https://airtable.com/shr0Wb9D1tfXCHqn6

Each item should include:
- Name* - full name
- title* - short descriptor
- bio* - Twitter style - 1-2 sentence (<140 characters)
- color* - hex number for the color that would represent this speaker
- twitter_username - optional reference to their Twitter page

### AudioTimestamps
Timestamped moments in the clip that change the map view and the active layers

Review it here: https://airtable.com/shrg0G3ztMriX0Fhy

- name* - Use something descriptive that would help you know the order and what's there ().
- segment* - associated with the audio clip from the [Segments](#segments) table.
- timestamp* - specific moment from the segment start.
- Geo* - This is the code that sets the location and the camera angle. Use this [location helper map](use https://demos.mapbox.com/location-helper/) to set up the angle and copy the code to this field.
- speed - experimental feature, not documented at this point.
- curve - experimental feature, not documented at this point.
- filter* - this field tells the data file which data-point to show from the current segment, other data-points will be hidden. Data points are edited as a geojson file on Mapbox Data.
- hide - check this to hide this item from the map
- show_layers - a Mapbox layer mentioned here will only show if mentioned here (hidden everywhere else)

### Assets
Experimental feature, not documented at this point.

### Audio Editing
Experimental crediting feature, not documented at this point.

### Settings
This is where we put some general settings for the map.

Review it here: https://airtable.com/shr1ghpOz7EMaLBFG

- about* - this is the rich text format that would appear in the about tab.
- title* - title of the map

### Issue Tracking
Used internally for project management and bug tracking

### Contact Form
Used internally for incoming inquiries

## Mapbox Architecture

### Geographic data file
@mushon

### Mapbox Style
@mushon

# How to create a new project based on this map's code

@akariv