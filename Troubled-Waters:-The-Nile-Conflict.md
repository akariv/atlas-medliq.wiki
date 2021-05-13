This is a map presenting a set of audio clips from different speakers, each with its own corresponding map views and custom map graphics.

You can find it here: https://medliq.art/troubled-waters-the-nile-conflict

Here you will learn how to:
* [How to add Content to this map](#how-to-add-content-to-this-map)
* [How to create a new instance of this map](#how-to-create-a-new-instance-of-this-map)

# How to add content to this map
This map does is provided as a one-of content and does not allow for additional edits. Please consider creating a new instance of the map inspired by this one.

# How to create a new instance of this map

This project consists of three moving parts:
- an [AirTable Base](https://airtable.com/shrgPyHamMPYI7axz), as the backend in which all information is stored (see the documentation on its [structure](#airtable-base-structure). (This is the link to the base for you to review and copy: https://airtable.com/shrgPyHamMPYI7axz)
- a MapBox Style, containing various elements which are used in the map (See more in the [map documentation](#mapbox-architecture))
- an Angular Component, which binds all the pieces together.

In order to create a new map, you need to duplicate these 3 components and add there your content.

More on duplicating AirTable bases can be found here: [[How To: Duplicate an AirTable Base]]

## Adding the Angular component

This project is an [Angular](https://angular.io) base project, which means that any new content must follow this framework's guidelines and rules.

The Speculative Tourism map is an instance of the `TalkingHeadsMap` component, which is a generic component that implements the logic of the map without referencing the specific content of the map.

To add new functionality to the map, you can either add it in your own component, or generalize the base component so that this functionality will be available to all maps that are based on it.

In order to create a new map component, use Angular's command

`$ ng g c maps/demo-map` (replace demo-map with your map's name)

It will create three files for code, html and style. The code and style files can be left as-is, and the html should contain the following content:

```html
<app-talking-heads-map
    id='troubled-waters-the-nile-conflict'
    airtableBase='appfJRhs6ZsWF5OtU'
    subtitle='Troubled Waters / '
    title='The Nile Conflict'
    infobarTitle='Troubled Waters: The Nile Conflict'
    infobarSubtitle='A turn of the tide in the Mediterranean'
    mapStyle='mapbox://styles/atlasmedliq/ckiocyuoy4o9217qsvjosbxxj'
>
</app-talking-heads-map>
``` 

(You need to replace the values based on your own content, of course).

Notice the `airtableBase` and `mapStyle` identifiers which bind this map to its content and map style.

To add the final component to the map, please follow the steps in [[How To: Add a new map to the project]]

## AirTable Base structure 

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

### Mapbox Style
This is how we built the map and the graphic layout:
1. We designed the base map as a style in [Mapbox](https://www.mapbox.com/designers/)
2. We copied a screenshot to [Affinity Designer iPad version](https://affinity.serif.com/en-us/designer/ipad/) so we can use a stylus to create vector-form hand lettering
3. Each of these vectors was exported as an SVG in (max size 512x512px) with a standard name format: segment+name+".svg" (for example: "mm3water.svg")
4. We then [dropped the SVGs](https://docs.mapbox.com/help/glossary/svg/) back into the Mapbox style

### Geographic data file
Now we needed to connect the SVGs to a data file. We used Mapbox tools for that:
1. We created a [dataset on Mapbox](https://docs.mapbox.com/studio-manual/reference/datasets/)
2. Each point marks the center of the SVG we want to position on the map and two properties:
  - segment - representing the ID of the audio-clip this point is a part of for example "ms2"
  - name - this is the ID of the specific item, usually we used the text that was used in the SVG itself
3. On the Mapbox style we used a [marker layer](https://docs.mapbox.com/studio-manual/examples/custom-icons-generic-markers/) to position the layers
4. The code dynamically uses the [source filter](https://docs.mapbox.com/help/glossary/filter/) functionality to dynamically show only the parts that are relevant to each point in the interaction
