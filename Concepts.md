## Spotify [:link:](https://github.com/gabrielsrs/TopTunes/tree/master/src/services/spotifyApi)
* Get artist infos from [`/search`](https://developer.spotify.com/documentation/web-api/reference/search) endpoint by [Axios config API Calls baseURL](https://github.com/gabrielsrs/TopTunes/wiki/Configurations#axios-config)
  * Request
     * Headers
          ```javascript
          headers: {
              "Authorization": `${await apiToken.getToken()}`
          }
          ```
          * `Authorization` - Bearer token to get API access
          * `apiToken.getToken()` - [Generate/Get API token](https://github.com/gabrielsrs/TopTunes/wiki/Concepts#utils)
     * Params
          ```javascript
          params: {
              q: artist, // artist name
              type: "artist", // artist as tipe
              limit: 5 // limite by 5
          }   
          ```
          * `q` <sub>string</sub> `Required` - The search query.
          * `type` <sub>array of strings</sub> `Required` - A comma-separated list of item types to search across.
          * `limit` <sub>integer</sub> - The maximum number of results to return in each item type.
  * Response
     ```javascript
     {
         id,
         name,
         images,
         external_urls: { spotify: spotify },
         followers: { total: total }
     }
     ```
     * `id` <sub>string</sub> - The Spotify ID for the artist.
     * `name` <sub>string</sub> - The name of the artist.
     * `images` <sub>array of ImageObject</sub> - Images of the artist in various sizes, widest first.
     * `external_urls` <sub>object</sub> - Known external URLs for this artist.
         * `spotify` <sub>string</sub> - The Spotify URL for the object.
     * `followers` <sub>object</sub> - Information about the followers of the artist.
         * `total` <sub>integer</sub> - The total number of followers.

***

* Top tracks of a artist from [`/artists/{id}/top-tracks`](https://developer.spotify.com/documentation/web-api/reference/get-an-artists-top-tracks) endpoint by [Axios config API Calls baseURL](https://github.com/gabrielsrs/TopTunes/wiki/Configurations#axios-config)
  * Request
     * Headers
          ```javascript
          headers: {
              "Authorization": `${await apiToken.getToken()}`
          }
          ```
          * `Authorization` - Bearer token to get API access
          * `apiToken.getToken()` - [Generate/Get API token](https://github.com/gabrielsrs/TopTunes/wiki/Concepts#utils)
  * Response
     ```javascript
     {
        name,
        album: { external_urls: { spotify: spotify } },
        album: { images: images }
     }
     ```
     * `name` <sub>string</sub> - The name of the track.
     * `album` <sub>object</sub> - The album on which the track appears.
         * `external_urls` <sub>object</sub> - Known external URLs for this album.
              * `spotify` <sub>string</sub> - The Spotify URL for the object.
     * `images` <sub>array of ImageObject</sub> - The cover art for the album in various sizes, widest first.

***

* Albums from a artist from [`/artists/{id}/albums`](https://developer.spotify.com/documentation/web-api/reference/get-an-artists-albums) endpoint by [Axios config API Calls baseURL](https://github.com/gabrielsrs/TopTunes/wiki/Configurations#axios-config)
  * Request
     * Headers
          ```javascript
          headers: {
              "Authorization": `${await apiToken.getToken()}`
          }
          ```
          * `Authorization` - Bearer token to get API access
          * `apiToken.getToken()` - [Generate/Get API token](https://github.com/gabrielsrs/TopTunes/wiki/Concepts#utils)
     * Params
          ```javascript
          params: {
              limit: 1
          }   
          ```
          * `limit` <sub>integer</sub> `Required` - The maximum number of items in the response
  * Response
     ```javascript
     response.data.items[0].images
     ```
     * `images` <sub>array of ImageObject</sub> - The cover art for the album in various sizes, widest first.
  * [Wiki References]()

## Utils [:link:](https://github.com/gabrielsrs/TopTunes/tree/master/src/utils)
  * Token
     * Get token method
          * Validate stored token
          * Get new token by _fetchToken() method, highlighted below
          * Return valid token
     * Fetch token method
          * Token from [`/token`](https://developer.spotify.com/documentation/web-api/tutorials/getting-started) endpoint by [Axios config refresh token baseURL](https://github.com/gabrielsrs/TopTunes/wiki/Configurations#axios-config)
              * Request
                   * Data
                     ```
                     {
                         grant_type: "client_credentials",
                         client_id: process.env.CLIENT_ID,
                         client_secret: process.env.CLIENT_SECRET
                     }
                     ```
                     * `client_id` - Client ID spotify from .env
                     * `client_secret` - Client Secret spotify from .env
              * Response
                   ```javascript
                   { 
                       access_token, 
                       token_type, 
                       expires_in // Convert to Data object
                   }
                   ```
          * Save token locally

## Dependencies [:link:](https://github.com/gabrielsrs/TopTunes/blob/master/package.json)
* Axios
> Axios is a robust and user-friendly HTTP client designed for making asynchronous HTTP requests to REST endpoints. It is particularly well-suited for interacting with the Spotify Web API, allowing you to easily send requests and handle responses efficiently.
* Express
> Express is a fast, unopinionated, and minimalist web framework for Node.js. It is used for building web applications and APIs, handling routing, middleware, and more.
* EJS (Embedded JavaScript)
> EJS is a simple templating language that lets you generate HTML markup with plain JavaScript. It integrates easily with Express to render dynamic web pages.
>> * Partials - Partials in EJS allow you to reuse pieces of your templates (like headers, footers, etc.) across different pages, making your code more modular and easier to maintain.
* SocketIO
> Socket.IO is a powerful library that facilitates real-time, bidirectional, and event-based communication between web clients and servers. Used here for  live updates, such as real-time search results, live data feeds, and instant error handling.

## Public [:link:](https://github.com/gabrielsrs/TopTunes/tree/master/src/public)
* Color scheme
  * Base colors
    * Blue - `#0C06C7` 
    * Green - `#1ED760` 
    * Merino - `#F5EFE0`

  * CSS root vars
    ```css
    :root {
      --white-clr: #FFFFFF;
      --black-clr: #000000;
      --main-clr: #0C06C7;
      --second-clr: #1ED760;
      --button-hover-clr: #13BC4F;
      --sub-text-clr: #333333;
      --components-grey-clr: #555555;
      --background-clr: #F5EFE0;
      --background-mask-clr: #f5efe0e6;
      --components-background-clr: #f5e2d5;
      --transparent-clr: #ffffff00;
    }
    ```
* Figures
     > Figures is used with is a free set of open-Source illustrations, with invisible background.

     * Home page

       <img alt="DancingDoodle.png" src="https://github.com/gabrielsrs/TopTunes/blob/master/src/public/assets/figures/DancingDoodle.png" width="20%">
     * About page

       <img alt="ZombieingDoodle.png" src="https://github.com/gabrielsrs/TopTunes/blob/master/src/public/assets/figures/ZombieingDoodle.png" width="20%">
     * 404 page

       <img alt="MessyDoodle.png" src="https://github.com/gabrielsrs/TopTunes/blob/master/src/public/assets/figures/MessyDoodle.png" width="20%">

     * [Wiki References](https://github.com/gabrielsrs/TopTunes/wiki/References#figures---open-doodles)


* Patterns
     > A simple online pattern generator, to fill parts from the background.

     * Home page

       <img alt="lines.png" src="https://github.com/gabrielsrs/TopTunes/blob/master/src/public/assets/images/lines.png" width="20%">
     * About page

       <img alt="doodle.png" src="https://github.com/gabrielsrs/TopTunes/blob/master/src/public/assets/images/doodle.png" width="20%">
     * Search page

       <img alt="plus.png" src="https://github.com/gabrielsrs/TopTunes/blob/master/src/public/assets/images/plus.png" width="20%">

     * [Wiki References](https://github.com/gabrielsrs/TopTunes/wiki/References#backgrounds-patterns)


* Icons
     > Use to improve user interface design and enhance user experience.

     * Disc (Used in navbar and 404 page)

       <img alt="disc.svg" src="https://github.com/user-attachments/assets/57abecc7-c375-45d7-923d-c6bc703b9b8e" width="4%">

     * Spotify (Used in search page, to artist/music <a> tags)

       <img alt="spotfy.svg" src="https://github.com/user-attachments/assets/67138441-105c-42e7-9301-513f4b6abd85" width="4%">

     * Menu (Used in resize width to show nav options)

       <img alt="menu.svg" src="https://github.com/user-attachments/assets/74beb5dc-6bc6-4c66-8170-a5ee0eb1d2a8" width="4%">

     * Submit (Used in search page to find artists)

       <img alt="submit.svg" src="https://github.com/user-attachments/assets/7025991d-6552-40d8-8255-78924119f0ae" width="4%">
     
     * Down Arrow (Used in resize width to show tracks)

       <img alt="downArrow.svg" src="https://github.com/user-attachments/assets/4845da6c-8c12-48c3-84b6-150805ee1f19" width="4%">

     * Up Arrow (Used in resize width to hide tracks)

       <img alt="upArrow.svg" src="https://github.com/user-attachments/assets/52e5da1f-8d31-4619-b894-1953c8f97c0d" width="4%">

     * [Wiki References](https://github.com/gabrielsrs/TopTunes/wiki/References#icons)
