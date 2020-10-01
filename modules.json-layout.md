This is the documentation for [modules.json](https://github.com/LittleImprovementsCustom/LittleImprovementsCustom/blob/master/storage/data/modules.json), which is the file used to add the info for new modules (resource packs).  
A `*` denotes that this is unnecessary if the module is hidden.

```js
[  // the root of the file
    {  // each module has its own object

        "id": "honeyJar",  // the id of the pack

        "label": "Honey Jar",  // the label displayed on the website *

        "description": "Changes honey bottle to a jar of honey, and renames the item.",  // the description displayed on the website *

        "iconType": "gif",  // [optional] the file extension of the pack icon. defaults to "png" if not included. *

        "category": // which category to put the module in on the pack picker. options are "aesthetic", "utility" and "fixes". defaults to "aesthetic.
        
        "hidden": false,  // [optional] if this is set to true, this pack will not be displayed on the website. used for invisible merged packs

        "incompatibilities": [  // [optional] the list of modules this is incompatible with
            {
                "id": "connectedSmoothStone",  // the id of the incompatible pack
                "useInstead": "honeyJarPlusConnectedSmoothStone"  // the id of the pack to replace the two incompatible packs with
            }
        ]
        
    }
]