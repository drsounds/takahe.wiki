# Endpoints

* /@:identity/playlists <- Returns list of playlists in JSON-LD format
* /@:identity/playlists/:slug/ <- Returns a given playlist in JSON-LD format

# Playlist data structure

````json
{
    "@context": "https://schema.org",
    "@type":"MusicPlaylist",
    "track": [
        {
            "@type": "MusicTrack",
            "name": "Test",
            "byArtist": "Test"
        }
    ]
}
````


