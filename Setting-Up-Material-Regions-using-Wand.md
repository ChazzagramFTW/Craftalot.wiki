# How to setup material regions with the wand
This is not a requirement as you may wish to make your game like bingo where players go out into the wild and grab resources, or even manually placing materials yourself, but this function allows you to create automatically restocking regions of materials players can use to get stuff to craft items!

## Step 1: Grab your Wand!
_Not in that way.._
To get started, simply use this command to grab the region wand in order to set up the regions:
| Command      | Usage         | Description                      |
| :--------    | :-------      | :-------------------------       |
| `wand`       | `/caa wand`    | Region selection wand for making material regions.      |

This will give you a stick labelled "Wand" which will be required for setting up regions.
It looks like this:

![image](https://github.com/ChazzagramFTW/Craftalot/assets/130920885/109291af-c5a2-4ccc-9f6b-fe3862d17e0a)

## Step 2: Select your Region.
A bit like world edit if you've ever used it before, you want to grab two corners of the area in which you want to put materials into. For example making a 3x3 cube which restocks materials. We will cover setting up the materials later.

**Firstly you want to follow these rules:**

**Left Click** - Select the first corner of the region.

**Right Click** - Select the second corner of the region.

It's recommended you make a region big enough to hold enough items for all players to simultaneously grab.

## Step 3: Defining the Region.
Once you have selected both corners of the region you are going to want to define it, by giving it a name.
I would recommend naming it the same name as the materials you are adding to it for better organisation (e.g. woodstone for a region which holds wood and stone.):
| Command      | Usage         | Description                      |
| :--------    | :-------      | :-------------------------       |
| `setregion`       | `/caa setregion {region-name}`    | Define the region and give it a name. |

Once created you can then check if the region exists by using this command, or checking the config file `materials.yml` in the Craftalot directory:
| Command      | Usage         | Description                      |
| :--------    | :-------      | :-------------------------       |
| `listregions`       | `/caa listregions`    | List out all currently existing regions. |

If you wish to delete a region, simply use this command:
| Command      | Usage         | Description                      |
| :--------    | :-------      | :-------------------------       |
| `delregion`       | `/caa delregion {region-name}`    | Removes an existing region. |

## Step 4: Give the region some Materials.
Right now we have a region without any materials to restock, in order for the region to do anything we need to give it a list of materials which it can restock throughout the game, which is the simplest part!

To give the region materials, you must enter Creative Mode and grab the materials which the region will restock. Place them in your inventory.
(The materials gathered **MUST** be placeable blocks (e.g. Sand, Logs, Bookshelves. NOT Blue Dye, Iron Ingot, etc.)

Once you've gathered some materials (e.g. Stone, Oak Logs), we can then place them into the region's dedicated inventory using this command:
| Command      | Usage         | Description                      |
| :--------    | :-------      | :-------------------------       |
| `setblocks`       | `/caa setblocks {region-name}`    | Open the materials GUI for the selected region. |

Once you have the Inventory open it will look like this:

![image](https://github.com/ChazzagramFTW/Craftalot/assets/130920885/9788e79d-f93d-4802-86a6-42d5732c502b)

Once you have this interface open, simply drag the materials you've got into the GUI _(the placement of the materials does not matter, as long as they are in the GUI's inventory they will be added upon closing.)_

![image](https://github.com/ChazzagramFTW/Craftalot/assets/130920885/6770814f-0db6-4356-973c-aa606ac3413d)

## Step 5: Give it a try!
Test if the region's restock function works by running this command to manually fill all regions with blocks:
| Command      | Usage         | Description                      |
| :--------    | :-------      | :-------------------------       |
| `restock`       | `/caa restock`    | Restocks all existing regions with their allocated materials. |

## Step 6: Rinse and Repeat!
Repeat this process for all regions you wish to create, there are no limits as to what you can create! Make the game custom to your liking!

Navigate to **Guide to making regions and the craftlist.** for more info on how to make the best possible game that works.