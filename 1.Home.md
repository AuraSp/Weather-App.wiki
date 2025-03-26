<a name="wiki-top"></a>
<p align="center">
<img src='https://github.com/AuraSp/Weather-App/blob/main/client/public/logo.png' width='300' height='auto' alt='App logo' />
</p>
<h3 align='center'>Mood Weather App</h3>

***

<p align='center'> Ever wondered what mood to bring with you before stepping outside? The <b>Mood Weather App</b> is here for you! Whether it's a ☀️<b>sunny</b> or a ☁️<b>rainy</b> day, this app helps you match your mood to the weather. </p>

<br>

### Folders setup
* Server side:
  * Due to _**CORS**_ issue, without cors browser extension, API will not give access to data.
  * Log function for **Client** side.
  * Storing to MongoDB.
* Client side:
  * Has additional **HELPER** folder for easier usability, which stores couple of assisting functions.
  * Inside **ASSETS** folder:
     * Included JSON file for weather wallpapers and icons according to meteo API conditions.
     * Included SCSS main style files and utilities, where _media.scss file for media queries also can be found.
  * Media queries** is being checked by assisting _**ScreenSize**_ function, which can be found inside **HELPER** folder.
  * '_**PUBLIC/**_' folder holds every wallpaper and icon for weather conditions.

<br>


Check for [Requirements](https://github.com/AuraSp/Weather-App/wiki/Requirements) and [How to run it](https://github.com/AuraSp/Weather-App/wiki/How-To-Run-It)