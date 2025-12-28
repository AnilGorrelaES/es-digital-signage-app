# Eternal Solutions - Digital Signage

We want create a vue and nodejs based digital signage app which can be run on a Rasberry Pi.

Requirements:
* Frontend UI Layer:
    * The UI should have different views to display which rotate evry few seconds
        * weather data for location
            * see if we can embed a widget/webpage
        * content - students who have classes today from
            * iCode - Calimatic API (refreshed every day)
            * Bright Horizons - Backup Camps (refreshed hourly)
        * media player: photos/videos from google drive

* Backend Layer:
    * Weather API
    * Calimatic API - Get students who have classes today
    * Bright Horizons API - To get backup camps for the day
    * Google drive api to get photos/album from drive

* Database layer:
    * store information as required (explore open source redis or superbase)
