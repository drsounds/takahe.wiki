# Endpoints

/@<identity>/playlists <- Returns list of playlists in JSON-LD format
/@<identity>/playlists/<slug>/ <- Returns a given playlist in JSON-LD format

# Playlist data structure

````json
{
"@Type":"Playlist",
"data":{
    "name":"Playlist",
    "items": [
        {
            "@type": "PlaylistItem"
        }
    ]
}
````


