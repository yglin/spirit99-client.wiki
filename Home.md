## Features
### View/Manipulate/Filter Resources
* Put markers of resource on the map as long as it has latitude and longitude.
* Resource could be anything: post, comment, user, item ...etc.
* Switching between different resources switch their markers on map.
* A specific resource may have 2 view templates - simple and detail views. ex: a post resource has a simple view presenting its title and thumbnail, and a detail view contains all its data such as author, content, comments ...etc.
* A specific resource's simple view could be embedded into other resource's detail view. ex: comment's simple view in post's detail view.
* A side view to list all simple views of resources located within current map area.
* Filter resources by its properties - any property of determinant types(number, string, text, date ...);
* Filter resources by its status - active, deleted, expired.
* Filter resources by category
* Filter resources by tag

### Map Navigation
* Basic pan/zoom from google-map-api
* Navigation history of map areas, go back/forward to previous/next map area.
* Find locations by address
* Locate user's geolocation



## Resources
### Station
Physically a restful server providing resources of posts, comments, votes, tags, items, varieties ...etc. 
#### Properties
* **id** - Identity name of station
* **portal URL** - Url link to get **portal**
* **portal** - Contains all meta data needed for acquiring/rendering/manipulating those resources of station.
* CRUD of posts on map
    * Create post at a specified location on map
    * A post's context includes ...
        * coordinates
        * address
        * title
        * marker's icon
        * content
        * author
        * create_time
        * modify_time
    * Show post's title and thumbnail on the marker
    * Show post's details
    * Move owned post's location
    * Edit owned post's context
    * Delete owned post
* Browse posts on map
* Browse posts on side list
* Filter posts
* User settings

# Development stuffs

[Develop Rules](https://github.com/yglin/spirit99-client/wiki/Develop-Rules)

[Develop Diary](https://github.com/yglin/spirit99-client/wiki/Develop-Diary)