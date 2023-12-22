# New Mastodon Endpoints for the 'musiverse'

* /@:identity/playlists <- Returns list of playlists in JSON-LD format

* /@:identity/playlists/:slug/ <- Returns a given playlist in JSON format with schema.org object types

````json
{
    "name":"Playlist",

    "items":[
        {
            "number": 1,
            "track": {  
                "recording": {  
                    "name": "Astralnaut",
                    "version": "Atmospheric Version",
                    "creators": [
                        {
                            "name": "Dr. Sounds" 
                        }
                    ],
                    "isrc": "SEX5S00101" 
                },
                "number": 1,
                "release": {
                    "name": "Astralnaut"
                }
            }
        }
    ]
}

````




# Federation

The data syndication format is based on JSON+LD around schema.org MusicPlaylist and MusicRecording object types for interoperability.

# Suggested implementation of consumers

Forking a mastodon client app (Elk for Web and IceCubes for iOS/Max, add Spotify or MusicKit (or similar integration) player integration to it and implement viewing own and other playlists and creating and updating playlist and track resolution based on the items according to the DSP api.
Spotify integration is a no brainer however they've become
even more restricted in the recent years, so the integrations must be split by separate branches, I am considering implementing it with MusicKit (Apple Music) and Spotify Web API.

# Track resolution

Apart from other playlist formats we do not enter any proprierty id in our playlist rows, such Spotify URI or Apple Music ID, instead our suggested resolution algorithm is following:
If recording row has ISRC, lookup based on that in the particular service api
Otherwise, search by track, version, album and artist titles

# Authentication

Based on Takahē auth system.

# Playlist data structure

## ActivityPub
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


