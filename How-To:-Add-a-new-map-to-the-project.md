# Adding the map to the project

Adding a new map to the project is done in two different locations:

- In the code, we need to update the routing parameters [here](https://github.com/akariv/atlas-medliq/blob/master/src/app/app-routing.module.ts) and the social sharing information [here](https://github.com/akariv/atlas-medliq/tree/master/data) and [here](https://github.com/akariv/atlas-medliq/blob/master/.github/workflows/deploy.yml#L48).
- In AirTable, we add the metadata of the map to the main base in the 'Maps' table: [https://airtable.com/shr4yoDmxEkzGEN0j]. This metadata includes all information that appears in the main page of the website.

Note that the url path needs to match in all locations, as they are currently not synced with one another.

# Updating the production website 

If you're working on a fork of this repo, then you're free to change these files yourself.
If you want to add the map to the site hosted at http://medliq.art, then please open a pull request with your modified code and include the metadata information there. 
