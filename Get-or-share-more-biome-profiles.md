If you've gone to the effort of creating a new .mt file for a Minetest mod or server, consider adding it here for others to use.

## Biome profiles for Mods

### Everness
[Everness](https://content.minetest.net/packages/SaKeL/everness/) is a mapgen, which aims to provide an endless array of beautiful biomes from the surface lands to the caverns with custom-painted textures
````
{ "name":"Everness", "biomeList":[
	{ "name": "Bamboo forest", "color": { "r":0, "g":255, "b":0 }, "y_min": 1, "y_max": 31000, "heat_point": 80, "humidity_point": 60 },
	{ "name": "Bamboo forest under", "color": { "r":0, "g":255, "b":0 }, "y_min": -31000, "y_max": -256, "heat_point": 80, "humidity_point": 60 },
	{ "name": "Baobab savanna", "color": { "r":219, "g":112, "b":147 }, "y_min": 1, "y_max": 31000, "heat_point": 80, "humidity_point": 30 },
	{ "name": "Coral forest", "color": { "r":199, "g":21, "b":133 }, "y_min": 6, "y_max": 31000, "heat_point": 60, "humidity_point": 50 },
	{ "name": "Coral forest deep ocean", "color": { "r":199, "g":21, "b":133 }, "y_min": -255, "y_max": -11, "heat_point": 60, "humidity_point": 50 },
	{ "name": "Coral forest dunes", "color": { "r":199, "g":21, "b":133 }, "y_min": 4, "y_max": 5, "heat_point": 60, "humidity_point": 50 },
	{ "name": "Coral forest ocean", "color": { "r":199, "g":21, "b":133 }, "y_min": -10, "y_max": 3, "heat_point": 60, "humidity_point": 50 },
	{ "name": "Coral forest under", "color": { "r":199, "g":21, "b":133 }, "y_min": -31000, "y_max": -256, "heat_point": 60, "humidity_point": 50 },
	{ "name": "Crystal forest"           , "color": { "r":218, "g":112, "b":214 }, "y_min":      6, "y_max": 31000, "heat_point": 35, "humidity_point": 50 },
	{ "name": "Crystal forest deep ocean", "color": { "r":218, "g":112, "b":214 }, "y_min":   -255, "y_max":   -11, "heat_point": 35, "humidity_point": 50 },
	{ "name": "Crystal forest dunes"     , "color": { "r":218, "g":112, "b":214 }, "y_min":      1, "y_max":     5, "heat_point": 35, "humidity_point": 50 },
	{ "name": "Crystal forest ocean"     , "color": { "r":218, "g":112, "b":214 }, "y_min":    -10, "y_max":    -2, "heat_point": 35, "humidity_point": 50 },
	{ "name": "Crystal forest shore"     , "color": { "r":218, "g":112, "b":214 }, "y_min":     -1, "y_max":     0, "heat_point": 35, "humidity_point": 50 },
	{ "name": "Crystal forest under"     , "color": { "r":218, "g":112, "b":214 }, "y_min": -31000, "y_max":  -256, "heat_point": 35, "humidity_point": 50 },
	{ "name": "Cursed lands", "color": { "r":105, "g":105, "b":105 }, "y_min": 6, "y_max": 31000, "heat_point": 45, "humidity_point": 85 },
	{ "name": "Cursed lands deep ocean", "color": { "r":105, "g":105, "b":105 }, "y_min": -255, "y_max": -11, "heat_point": 45, "humidity_point": 85 },
	{ "name": "Cursed lands dunes", "color": { "r":105, "g":105, "b":105 }, "y_min": 1, "y_max": 5, "heat_point": 45, "humidity_point": 85 },
	{ "name": "Cursed lands ocean", "color": { "r":105, "g":105, "b":105 }, "y_min": -10, "y_max": -2, "heat_point": 45, "humidity_point": 85 },
	{ "name": "Cursed lands swamp", "color": { "r":105, "g":105, "b":105 }, "y_min": -1, "y_max": 0, "heat_point": 45, "humidity_point": 85 },
	{ "name": "Cursed lands under", "color": { "r":105, "g":105, "b":105 }, "y_min": -31000, "y_max": -256, "heat_point": 45, "humidity_point": 85 },
	{ "name": "Forsaken desert", "color": { "r":189, "g":183, "b":107 }, "y_min": 4, "y_max": 31000, "heat_point": 100, "humidity_point": 30 },
	{ "name": "Forsaken desert ocean", "color": { "r":189, "g":183, "b":107 }, "y_min": -8, "y_max": 3, "heat_point": 100, "humidity_point": 30 },
	{ "name": "Forsaken desert under", "color": { "r":189, "g":183, "b":107 }, "y_min": -31000, "y_max": -256, "heat_point": 100, "humidity_point": 30 },
	{ "name": "Forsaken tundra beach", "color": { "r":222, "g":184, "b":135 }, "y_min": -3, "y_max": 1, "heat_point": 10, "humidity_point": 10 },
	{ "name": "Forsaken tundra", "color": { "r":222, "g":184, "b":135 }, "y_min": 2, "y_max": 31000, "heat_point": 10, "humidity_point": 10 },
	{ "name": "Forsaken tundra ocean", "color": { "r":222, "g":184, "b":135 }, "y_min": -255, "y_max": -4, "heat_point": 10, "humidity_point": 10 },
	{ "name": "Forsaken tundra under", "color": { "r":222, "g":184, "b":135 }, "y_min": -31000, "y_max": -256, "heat_point": 10, "humidity_point": 10 },
	{ "name": "Frosted icesheet", "color": { "r":220, "g":220, "b":220 }, "y_min": -8, "y_max": 31000, "heat_point": 0, "humidity_point": 93 },
	{ "name": "Frosted icesheet ocean", "color": { "r":220, "g":220, "b":220 }, "y_min": -255, "y_max": -9, "heat_point": 0, "humidity_point": 93 },
	{ "name": "Frosted icesheet under", "color": { "r":220, "g":220, "b":220 }, "y_min": -31000, "y_max": -256, "heat_point": 0, "humidity_point": 93 },
] }
````

## Part of the heavylifting can be done by MT itself
````
function my_register_biome(x)
        core.log("action", "AMIDST BIOME: ".."{ \"name\": \""..x["name"]
                                           .."\", \"color\": { \"r\":0, \"g\":0, \"b\":0 }"
                                           ..", \"y_min\": "..x["y_min"]
                                           ..", \"y_max\": "..x["y_max"]
                                           ..", \"heat_point\": "..x["heat_point"]
                                           ..", \"humidity_point\": "..x["humidity_point"].." },")
        minetest.register_biome(x)
end
````
you can use the above routine instead of minetest.register_biome, this way you can just grep your logs

## Biome profiles for Servers with customized biomes

\<tumbleweeds>