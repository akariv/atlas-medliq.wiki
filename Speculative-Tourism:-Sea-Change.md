This is a timeline for historic and speculative geographic narratives. It allows to create events in the form of media on the map (audio, YouTube embeds, images, fake tweets, fake Wikipedia articles, fake Instagram embeds etc...

You can find it here: https://medliq.art/speculative-tourism-sea-change

Here you will learn how to:
* [How to add Content to this map](#how-to-add-content-to-this-map)
* [How to create a new instance of this map](#how-to-create-a-new-instance-of-this-map)
* [How to create a new project based on this map's code](#how-to-create-a-new-project-based-on-this-maps-code)

# How to add content to this map
The Sea Change storyline was conceived as a complete piece. However if you are interested in suggesting new item to the timeline, the authors would love to talk to you. Please contact them here: https://airtable.com/shrVFdAjiZeZ3of9o

# How to create a new instance of this map

## Duplicate the project
@akariv

## Duplicate the DB
@akariv

## Conect the two
@akariv

## Tables structure:
The data that feeds this map is structured through a set of tables we will describe below:

### Content
This is where we manage each item on the timeline and connect it to map views etc...

Review it here: https://airtable.com/shrUSOfb1JQzgyaw1

Each item should include:
- Title*
- Type*: `Audio` / `Video` / `Image` / `Twitter` / `Instagram` / `Wikipedia`
- map_view* - what do we see on the map, we set it up on the [MapViews](#mapviews) table
- Variants: `full` / `medium` (how large will the item appear on the timeline)
- And a set of additional optional fields based on the type of the item (their titles are mostly self explanatory)

### Timeline
This table manages the publishing of the content to the timeline
Review it here: https://airtable.com/shr4VT39KOVQk1D6u

Each item should include:
- Content* - linked to items from the [Content](#content) map
- Date* - at this point the timeline shows only the year
- Status* - `draft` items will not appear on the timeline until they are switched to `staging` or `published`

### MapViews
This sets a reusable view of the map including geolocation, camera angle and dynamic layers

Review it here: https://airtable.com/shrme8ZypQ2eIqTCy

Each item should include:
- Name* - Use something descriptive that would help you know what's there.
- Geo* - This is the code that sets the location and the camera angle. Use this [location helper map](use https://demos.mapbox.com/location-helper/) to set up the angle and copy the code to this field.
- map_layers - This is a list of the Mapbox layer groups you would like to turn on in this map view, they are listed on the [MapLayers](#maplayers) table. Leaving it blank would leave the map as-is.

### MapLayers
Each item here is a composition of Mapbox layers to turn on or off together. We would mention only the Mapbox layers we might want to turn on or off at some point.

Review it here: https://airtable.com/shrdLXlAycHnLD7IZ

Each item should include:
- Name* - Use something descriptive that would help you know what's there.
- on_layers* - which layers are turned on when this item is selected? Use the exact name of the layer from the Mapbox style (no spaces).
- MapViews - shows which [mapiews](#mapiews) make use of this item.

### AudioTimestamps
Experimental feature, not documented at this point.

### Authors
Experimental crediting feature, not documented at this point.

### Settings
This is where we put some general settings for the map.

Review it here: https://airtable.com/shrG4VHrT0XwnDxqg

- about* - this is the rich text format that would appear in the about tab.
- from year* - earliest year of the timeline.
- to year* - latest year of the timeline.
- start year* - the year the timeline should start on.
- inline css - experimental feature, not documented at this point.

### Issue Tracking
Used internally for project management and bug tracking

### Contact Form
Used internally for incoming inquieries

# How to create a new project based on this map's code

@akariv