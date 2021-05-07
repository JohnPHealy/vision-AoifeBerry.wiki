Welcome to the vision-AoifeBerry wiki!

When I first thought of the theme, the first thing that came to mind was a dungeon. So I wanted to make a dungeon game where light was the most important factor. My first step was to draw out a level on paper. 

![](https://media.discordapp.net/attachments/612849777696309248/840021035767824404/IMG_20210507_012300.jpg?width=521&height=676)

It would be a pretty basic layout with some jumps, and enemies patrolling back and forth. You would need to find the key to get to the end. the main premise of the story is that your cat has gotten lost in the dungeon and so you follow them in to rescue them. 

My next step was to make the white box level. I made the basic building blocks and then put them together like the image. I then worked on the basic mechanics, like movement, health and the light mechanic. You start with a set amount of light, if you walk into the light source you gain light and it will fade over time leaving you in darkness. I set up enemies that would go back and forth on two patrol points. if the player walked into one they would take damage. I also put in a trap, if you stood on a certain block spikes would come from the ground, and if the player was near them they would take damage.

Next was the playtest, 

![](https://cdn.discordapp.com/attachments/612849777696309248/840028025776898078/frustrating.png)

I have really bad internet so Parsec made it hard to do a proper playtest, but I was able to figure out some bugs and things people wanted to change. The controls were really awkward so I ended up going through a few iterations after the playtest. I set up that when you clicked on the ground the player would move to that position, but that took out the need to jump, so I went and made a third way of moving that was smoother and felt better in the level.
The player also had a problem with the original movement that allowed them to move through walls even if they had colliders. Changing up the movement fixed that. Some people were confused about controls so I set up a controls screen in the main menu to explain better. Also people felt that the level was too linear so I expanded it a bit to try and make it more interesting. 

![](https://cdn.discordapp.com/attachments/612849777696309248/840028035003973642/change.png)

There was an error I had made early on where I hadn't set some sections to be ground so the player couldn't reach certain areas, with the playtest I was able to find out where they were.

![](https://cdn.discordapp.com/attachments/612849777696309248/840028043749490728/change1.png)

After the playtest I worked on refining the mechanics. A friend outside of college also had a look at the game. He felt like I could do something more interesting with the enemies rather then them just walk back and forth. After having a look at what I could do I settled on the enemies following the player on a Navmesh, but they can not go near the player if they have light. To make it clearer how much light the player has left I added in another bar underneath the health bar. 

After I had everything working, I began adding in materials, textures and sounds. trying to bring the game to life a bit more. I added in a menu to make the game easier to navigate and allowing the player a way to quit the game. 

This project was really fun and it gave me a lot of chances to learn more about what goes into a game. On my next project I would really like to focus some more on time management. There was a lot of stuff that i wanted to add that I ended up not having time to do. Like a treasure and score system.

A link to the Built version on Itch.io.

[VisionThemeGame](https://effberry.itch.io/visiontheme)