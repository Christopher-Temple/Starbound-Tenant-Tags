Put the mod folder into your ../Starbound/mods/ directory for testing. If anything you change/add causes the game to crash or something doesn't work, feel free to add me on Reddit (which I am not on too often) or Steam (https://steamcommunity.com/id/projectmayhem1983/) if you use Steam. I am much more active on Steam.


****Tenant Object Files****

objectName - The name of the object referenced in the games code. This needs to be as unique as possible. I always put a mod tag, user name tag, or both in front on my names. So for this tenant tag mod you will see everything stats with tt_ for uniqness.

colonyTags - These are the tags the game looks for when spawning tenants. You can use the same tag multiple times. As you can see in the spooky.object file, I used spooky 24 times which is the requirement to spawn a spooky tenant. https://starbounder.org/Tenant has a list of all requirements. For mods support, you will have to unpack peoples mods and see what their tenant requirements are.

rarity - The rarity of the item. Only used for displaying the word Common, Uncommon, Rare, or Legendary on tooltips

description - the description shown on tooltips

shortDescription - The name you see in game when looking at the various UIs and tooltips. Does not have to be unique

race - I have no idea what this is used for since the colonyTags is what determines what tenant spawns

category - The category the item belongs too

price - how much it's worth

inventoryIcon - the icon that shows in the inventory. Most icons are 16x16 with the exceptions of weapons which the game scales down automatically for icons. You can make an icon for each tagger and set it, or just let them all use the same default icon

orientations - Sets how the image appears. The dualImage lets the game know its using the same image no matter if we are facing left or right. Anchors lets the game know it attachs to background tiles. You can also set this to left, right, top, or bottom. You can also set multiple anchors by putting  "anchors" : [ "background", "top", "bottom" ]



****Crafting Station****


A lot of the same info as above, with a few extra things

interactAction & interactData - tells the game we are opening an interface and what interface we are opening. The filter tag lets the game know only recipes with the tenant_tag_station filter can appear on this crafting station's interface




****Recipes****

input - the items it takes to craft this recipe. I set it to 1 money. You can find item names on starbounder.org, just search for what you want and scroll down to the Data section. There you will see objectName or itemName that gives you the reference name for spawning the thing.

If you want to use multiple items to craft, the input would looks like this:
"input" : [
    { "item" : "money", "count" : 1 },
	{ "item" : "ironbar", "count" : 1 },
	{ "item" : "copperbar", "count" : 1 }
  ],

Just add a comma after each line except the very last one

output - the thing being crafted and how many are being crafted

groups - This matches the filter listed on the crafting station. This lets the game know this recipe can show up on the station with a matching filter. The station used to craft tenant tags is set to be crafted at the inventors table Tier 1



****Interface****

To change the icon that shows on the crafting station's interface, look in the /interface/crafting folder for tenant_station.png

To change the interface's main title and subtitle, open the config file at /interface/windowconfig/ and look for the following:

 "windowtitle" : {
      "type" : "title",
      "title" : " Tenant Tag Station",
      "subtitle" : " ^#b9b5b2;The easy way to get the tenant you want! ",
      "position" : [-5, 252],
      "icon" : {
        "type" : "image",
        "file" : "/interface/crafting/tenant_station.png",
        "position" : [0, -20],
        "zlevel" : -1
      }
	  
requiresBlueprint is set to false, so all tags are craftable without needing to learn the blueprint. Learning blueprints generally involves adding learnBlueprintOnPickup to an item/object or adding default recipes to the player.config or species files. This is less work.

**** Player Config Patch****

The player config patch teaches the player how to make the crafting station by default.

****NOTE****

You will see a lot of things referenced that are not in this mod folder. They are vanilla assets and I am just referencing their path. Once you get into modding, unpacking the vanilla assets is one of the first things you will do to help learn about modding.

If you have trouble getting a tenant to spawn when testing, make sure to double check the number of tags you have on the object. For example, when testing the hazmat tenant, I could not get it to spawn. When I counted the tags, I had 14 odd and 13 science, and he requires 14 of both tags.


****UPLOADING TO STEAM****

If you want to upload the mod to Steam when you are done, launch Starbound and choose Mod Uploader tool. Click the Select Mod Directory button at the top left. Navigate to the mod folder and double click it. Once you are in the mod folder click on Select Folder. 

The name, title, author, version, and simple description should auto-fill from the metadata file I created. Feel free to update/change all of it. You can also create a mod preview image that will display in the workshop. Once you are ready, click upload to steam!

By default, Steam will set your mod to hidden, you will have to go into your profile content and change the visibility.





