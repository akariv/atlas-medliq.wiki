# Creating a new map component

This project is an [Angular](https://angular.io) base project, which means that any new content must follow this framework's guidelines and rules.

All maps follow a very similar pattern, which you can use as inspiration when building your own map.

In the cases of 'Speculative Tourism' and 'Troubled Waters', they are both based on generic components which you can easily reuse to create similarly looking maps with different content. Read more about those maps in their respective pages.

Therefore, adding new functionality to the map, can be done either adding it in your own component, or generalizing the base component so that this functionality will be available to all maps that are based on it.

In order to create a new map component, use Angular's command

`$ ng g c maps/demo-map` (replace demo-map with your map's name)

It will create three files for code, html and style - update these files as you see fit. You can crate other utility components or classes based on your needs.

# Adding the map to the project

Adding a new map to the project is done in two different locations:

- In the code, we need to update the routing parameters [here](https://github.com/akariv/atlas-medliq/blob/master/src/app/app-routing.module.ts) and the social sharing information [here](https://github.com/akariv/atlas-medliq/tree/master/data) and [here](https://github.com/akariv/atlas-medliq/blob/master/.github/workflows/deploy.yml#L48).
- In AirTable, we add the metadata of the map to the main base in the 'Maps' table: https://airtable.com/shr4yoDmxEkzGEN0j . This metadata includes all information that appears in the main page of the website.

Note that the url path needs to match in all locations, as they are currently not synced with one another.

# Updating the production website 

If you're working on a fork of this repo, then you're free to change these files yourself.
If you want to add the map to the site hosted at http://medliq.art, then please open a pull request with your modified code and include the metadata information there. 

# What if I don't want to work with Angular?

You can always host your map on a separate site and add a link to it from the site's main page, but you won't be able bundle it with the rest of the site and host it at the same location.

