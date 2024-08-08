## .env example
```env
PORT=3000
CLIENT_ID=your-spotify-client-id
CLIENT_SECRET=your-spotify-client-secret
```

## Axios config
- Base config from APIs calls
```javascript
{
    baseURL: "https://api.spotify.com/v1"
}
```
- Base config from refresh token
```javascript
{
    baseURL: "https://accounts.spotify.com/api",
    headers: {
        "Content-Type": "application/x-www-form-urlencoded",
    },
}
```
- Path from axios config [src/config/axios.js](https://github.com/gabrielsrs/TopTunes/blob/master/src/config/axios.js)