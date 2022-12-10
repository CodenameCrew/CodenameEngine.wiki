# The Files
- Chart files are placed in the `/data/charts` folder.
- Audio files are placed in the `/songs` folder.
- `freeplaySongist.json` is placed in `/data`, used for putting all songs into the Freeplay Menu.

# FreeplaySonglist Options

| Variable | Information |
| --- | --- |
| `addOGSongs` | Adds the base Friday Night Funkin' main week songs into the freeplay menu. |
| `songs` | List of Songs. |
| `songs.name` | Name of the Song. |
| `songs.icon` | Name of the Icon next to the Song. |
| `songs.color` | Hex color of background. |

# FreeplaySonglist Example
```json
{
    "addOGSongs": false,
    "songs": [
        {
            "name": "Bopeebo",
            "icon": "dad",
            "color": "#9271FD"
        },
        {
            "name": "Fresh",
            "icon": "dad",
            "color": "#9271FD"
        },
        {
            "name": "Dadbattle",
            "icon": "dad",
            "color": "#9271FD"
        }
    ]
}
```