Welcome to the MegaLogger wiki!

This wiki will help you understand how to use the new PlayerDeath logging commands to investigate a player death report / complaint.
<BR>
Commands:<BR>
/deathlog                      - This command when used by itself simply lists all recent deathLog entries.<BR>
/deathlog id `<number>`          - Used to view a specific death log by it's id number.<BR>
/deathlog player `<player_name>` - Used to search for deaths involving a specific player.<BR>
/deathlog include `<reason>`     - Used to search for deaths involving a specific type of death, (FALLING,LAVA,MONSTER etc.)<BR>
/lookup                        - This command when used by itself will pull up the latest 50 stored deaths. **<BR>
/lookup player '<player_name>'   - Used to search for deaths involving a specific player.<BR>
/lookup between '<Start_Date> <End_Date>' - Used to search for a death that happened between two date ranges.<BR>
 ** when looking up simply click on the desired deathlog in chat for more detailed information.<BR>
Deathlog now supports looking up past events, previously they were only accessible until the server restarted.<BR><BR>

<BR><BR>
When you invoke /deathlog with no other arguments you'll get a screen of results (if any exist).  You'll see a screen similar to the image below.<BR>
![deathlog1](https://user-images.githubusercontent.com/7481221/187533126-fc34413d-9593-4773-b6de-2ced550a046f.PNG)


You may hover your mouse over a specific record to see what items were lost by the player, or if the record has already been reimbursed.  Note enchanted items will be identified with the word *Enchanted* in yellow.   This can make it easy to see if a player lost a valuable enchanted item.
![deathlog2](https://user-images.githubusercontent.com/7481221/187533348-e90a1d2d-392c-4077-a836-629dd3e8ad0c.PNG)


If you click on the record you want in chat, it will automatically pull it up details about the event for you.
![deathlog3](https://user-images.githubusercontent.com/7481221/187126959-78d6627a-453b-4217-8be8-c41f3e6bc0a3.PNG)

As you can see in the above image, the date / time of the death are recorded along with who / what killed the player.
There will be a location shown as well that if clicked on will teleport you directly to the spot the player died.

Followed by a list of items they were carrying...   <BR>
Note if the items have NOT been picked up by anyone they will show up gray.   <BR>
*RECOVERED* (colored green) are items that were picked up by the player who died. <BR>
*PLAYER*    (colored red) are items that were picked up by another player ( also named)<BR>
*CREATURE*  (colored purple) are items that were picked up by a creature (villager, zombie etc)<BR>
*ENTITY*    (colored gray) would be items picked up by a hopper or other non living entity.<BR><BR>

Down at the bottom (and provided you are high enough rank)  there will be a REIMBURSE link.   Clicking this will recreate every single item the player was carrying and load it into YOUR inventory.    This will also lock the death event and prevent any further automatic reimbursals.


**A note on enchanted items**  
![deathlog4](https://user-images.githubusercontent.com/7481221/187129448-b4759857-d8e8-4fc9-b626-ff6f3d2679b8.PNG)
if a player had items that were enchanted when you mouse over them you can look and verify the enchants reported by the player on a potential lost item are valid.  As well as the condition of the item and name if it so has one.

