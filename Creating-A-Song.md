# The Files
- Chart files are placed in the `/data/charts` folder.
- Audio files are placed in the `/songs` folder.
- `freeplaySongist.json` is placed in the `/data` folder, used for putting all songs into the Freeplay Menu.

# FreeplaySonglist Options

| Variable | Information |
| --- | --- |
| `addOGSongs` | Adds main week songs into the Freeplay Menu. |
| `songs` | List of Songs. |

| Songs | Information |
| --- | --- |
| `name` | Name of the Song. |
| `icon` | Name of the Icon next to the Song. |
| `color` | Hex color of background. |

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