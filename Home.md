# Table of Contents
* [Introduction](#introduction)
* [Tutorial](#tutorial)
  * [Creating Snitches](#creating-snitches)
  * [Checking Snitches](#checking-snitches)
* [Type of Snitches](#type-of-snitches)
* [Cull Time](#cull-time)
* [Citadel Ranks and JukeAlert](#citadel-ranks-and-jukealert)
* [List of Commands](#list-of-commands)

# Introduction

JukeAlert provides an easy-to-use means by which one can record player activity within an 11 block radius.

# Tutorial

## Creating Snitches

To create a snitch [reinforce](https://github.com/drjawa/Introduction-to-Civcraft/wiki/Citadel:-A-Guide-to-Protecting-Your-Legos#tutorial-to-using-citadel) a jukebox or a noteblock. This will create an active snitch block. Jukeboxes snitches will save logs and notify you whenever someone enters the 11 block radius of the snitch, whereas noteblock snitches only notify.

> **Recommendation:** It is highly recommended to properly name your snitches with `/janame` to make your own life easier when trying to determine the general location of the snitch.

Access to a snitch can be controlled with [Citadel groups](https://github.com/drjawa/Introduction-to-Civcraft/wiki/Citadel:-A-Guide-to-Protecting-Your-Legos#group-reinforcement). By reinforcing the snitch to a group with `/ctr group group-name`, any member and above on the group will receive snitch notifications.

> **Note:** If you are receiving a snitch notification and are unsure what group that snitch is part of then use `/jalookup x y z` to find out.

## Checking Snitches

Walk within the radius of the snitch you are in the group for and type `/jainfo`. This will load the snitch logs for the first page. You can check other pages by typing `/jainfo page-number`. Only jukebox snitches save logs and as such using `/jainfo` only loads logs for jukebox snitches.

# Type of Snitches

|Name            |Functions                       |Time before cull|
|----------------|--------------------------------|----------------|
|Jukebox         |Notifies of entry and saves logs|Two weeks       |
|Noteblock       |Notifies of entry               |Four weeks      |


> **Note:** Both snitch types have the same 11 block radius.

# Cull Time

Snitches stop being active if a moderator or owner does not walk within the radius of the snitch after enough time has passed. Once a snitch reaches hours before cull, then it will stop being active on the next server restart if it isn't updated. To prevent a snitch being culled, a moderator or owner in the same group as the snitch must walk within the radius of the snitch. This resets the time before that snitch will be culled. This is also called refreshing or updating a snitch. Members cannot refresh or update a snitch.

Type `/jalist [page-number]` to see which snitches are close to being culled. This command requires moderator or owner rank in the citadel group. The list is sorted by lowest to highest cull time. This allows you to easily check which snitches need to be updated.

# Citadel Ranks and JukeAlert

As mentioned in the [citadel rank section](https://github.com/drjawa/Introduction-to-Civcraft/wiki/Citadel:-A-Guide-to-Protecting-Your-Legos#group-ranks), different ranks on a group have different powers when it comes to a JukeAlert.

Owners and moderators can create, refresh, change the group the snitch is on, and see the snitches in the group with `/jalist`.

Members can use `/jainfo` and `/jalookup` to check the snitch and see what group it is part of and will receive snitch notifications. However, they can't refresh a snitch to keep it from being culled nor can they see the snitch on /jalist.

Owner can create snitches, add moderators

***

# List of Commands

|Name                                                                      |Command                      |
|--------------------------------------------------------------------------|-----------------------------|
|Display JukeAlert Help                                                    |/jahelp                      |
|Display first page of snitch logs in chat                                 |/jainfo                      |
|Display specified page of snitch logs in chat                             |/jainfo [page-number]        |
|Display snitches in chat                                                  |/jalist                      |
|Display next page of snitches                                             |/jalist [page-number]        |
|Name the snitch                                                           |/janame []                   |
|Use the coordinates to look up the citadel group the snitch is on         |/jalookup <x> <y> <z> [world]|
|Displays group ignore list                                                |/jamute                      |
|Add/remove group to/from ignore list until server restart                 |/jamute [group-name]         |
|Add/remove all groups to/from ignore until server restart                 |/jamute [*]                  |
|Clear snitch logs in the snitch                                           |/jaclear                     |

<> = mandatory [] = optional 