## Spotify
* Get artist infos from `/search` endpoint
  * As params is passed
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
  * For response is get the followers fields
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

* Top tracks of a artist from `/artists/{id}/top-tracks` endpoint



## Dependencies
    - Axios
    - Express
    - Ejs
      - Partials
    - SocketIO
## Assets
    - Color Scheme
    - Figures
      - To References
    - Patterns
      - To References
    - Icons/SVG
      - To References