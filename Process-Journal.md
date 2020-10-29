# 10-7-2020
While playing some Quake to get some inspiration and to better familiarize myself with it, I had a vision of an arch going through a level. I decided to go with this idea, as it seemed like a good thing to design around. I came up with a the theming as I was writing the manifesto: an old sewer system. I'm imagining a map that's silent apart from the player noises and an loop of the sound of water dripping in the distance, hopefully I can implement the former.

Aside from creating this repo, the manifesto, the readme, and currently this very journal, I'll be making a 2D diagram. I'm currently thinking about whether or not I want to put some water underneath the Arch for players to swim in and exit out of at various spots on the map. I will see how I feel when making the diagram. I also need to think about how I want to design the side rooms; I know that they're going to have powerups/goodies of some sort, and that they should have corners.

# 10-7-2020 (cont)
I just completed my Map Diagram. It turned out largely how I expected, but I decided to add some things like two pillars adjacent to the arch, and a higher ceiling for the side rooms on the left and right. I also added some ledges on diagonal corners of the room with powerups.

# 10-21-2020
Much has been done since the previous entries. For starters, I created and shaped the basic layout of the map last week. I mostly stuck to the diagram, and I was able to playtest with three people from class, and that was very illuminating. The main takeaway for me was that the map was too big. So during my revision process, I shrunk it immensely. Overall it seemed like my playtesters quite enjoyed the map. One of them said he saw what I was going for, so that made me quite pleased.

![](https://github.com/rhruocco/AquaticArch/blob/master/images/Screenshot%20(563).png?raw=true)

So, my main goal was to condense the map, as I had greatly overestimated players' size, and also I hadn't really considered the fact that only a maximum of 4 people would be playing on it at once. Another thing I had noticed during testing was that the map could've used more in it. This was in part due to it being too big, but I also felt that I needed add more areas and/or cover.

![](https://github.com/rhruocco/AquaticArch/blob/master/images/Screenshot%20(567).png?raw=true)
![](https://github.com/rhruocco/AquaticArch/blob/master/images/Screenshot%20(566).png?raw=true)
![](https://github.com/rhruocco/AquaticArch/blob/master/images/Screenshot%20(565).png?raw=true)
![](https://github.com/rhruocco/AquaticArch/blob/master/images/Screenshot%20(564).png?raw=true)

Here are some major changes I made:
* Reduced map size in general. Brought the east side closer to the west side of the map, adjusted other geometry as needed.
* Added another way to get to the side rooms in the form of four hallways (two on each side) on the bottom floor, complete with some shotgun shells at the end.
* Replaced one of the nailgun powerups on the tiny corner plats in the main room with a super nailgun.
* Adjusted pillars in the side rooms to be askew from each other to prevent direct line of sights.
* Brought the ceiling down lower.
* Adjusted the geometry of the side plats in the main room to be more interesting. The platforms closest to the arch in the middle are curved so as to allow people underneath them to use them as a makeshift roof to protect them from fire above.

One change that I decided _not_ to make is an underwater section underneath the main room, with four entrances around the map. This would obviously fit in well with the map's theming, but after thinking about it, I came to the conclusion that it would make the map too sprawling for just 4 people. Although maybe it is a bit silly that a map called Aquatic Arch doesn't have any water in it...I look at it as me choosing good design over visual theming.

![](https://github.com/rhruocco/AquaticArch/blob/master/images/Screenshot%20(562).png?raw=true)
![](https://github.com/rhruocco/AquaticArch/blob/master/images/Screenshot%20(561).png?raw=true)
![](https://github.com/rhruocco/AquaticArch/blob/master/images/Screenshot%20(560).png?raw=true)
![](https://github.com/rhruocco/AquaticArch/blob/master/images/Screenshot%20(559).png?raw=true)

My next task will be to transform the map from a drab looking orange box to a creepy old sewer, complete with some dripping water to make up for the lack of any in the level.

# 10-29-2020
As of last night, Aquatic Arch is complete!

Yesterday was a long session of texturing, lighting, and last minute design changes that I surely should've done sooner.

Overall reception of the map from last week's playtest was lukewarm, I'd say. Unfortunately one player was unable to participate because they were in the process of redownloading NQuake, so measuring how most players would like the map based on these stats alone was a bit difficult.

![](https://github.com/rhruocco/AquaticArch/blob/master/enjoyment.PNG?raw=true)
![](https://github.com/rhruocco/AquaticArch/blob/master/fidningpowerups.PNG?raw=true)
![](https://github.com/rhruocco/AquaticArch/blob/master/findingothers.PNG?raw=true)
![](https://github.com/rhruocco/AquaticArch/blob/master/layout.PNG?raw=true)
![](https://github.com/rhruocco/AquaticArch/blob/master/strategicplacement.PNG?raw=true)
![](https://github.com/rhruocco/AquaticArch/blob/master/strategicplacement.PNG?raw=true)

For that last one, the reason I received a 10 from one player was because I accidentally included a spawn point inside of a brush, meaning they had to kill themselves via the console everytime they spawned there. A foolish mistake, but an easy fix.

Overall, I still didn't really feel satisfied with the core level design of the map. I thought there was a decent level in there, somewhere, but it hadn't been fully realized.

The map was, still, too big. So, I needed to slim it down by moving the surrounding walls closer together. I also decided to bring the ceiling down quite a bit, because I think the empty space overhead was making the map feel quite empty. I also made the side rooms more cramped as part of another big change which I'll go into later.

I still wanted the arch in the center to be the...well, centerpiece of the map. But, after two playtests, I realized that having a long bridge across your map was not very fun...at all. So I made three major changes to it. First, I brought it closer to the floor, so that players below had an easier shot at those above them. Then, I added a pillar in the middle of the arch, so that players on opposite ends of it can't see each other. Finally, I added an octagon around said pillar that players could run around, complete with some armor to entice them to go to it. I also moved some pillars so that they made tiny, makeshift walls around the octagon, to provide some cover for those on it, and to give those who may want to fight on it a semi-enclosed space to do so.

I also added smaller versions of the pillar in the middle to the empty spaces beneath the arch, to break up the long stretches of emptiness that were there prior.

Another grip I had with the map: the hallways were too long! For most hallways in the map, I solved this problem by simply placing a pillar in the middle of them, that way players had something to use as cover if they met each other there.

For the hallways on the second floor, which were WAY too long, I broke them up by adding a hole in the floor, with some planks above it forming an X. I wanted players to see across this hole, but not jump over it, and since there wasn't a glass texture, this was the second best thing.

Finally, I also managed to solve the map's boring flatness. This was done by adjusting the heights of the side room floors while maintaining the height of the main room floor, and then adding ramps. They might seem like simple changes, but I think they go a long way in making the map feel much better to play on, as well as giving it a fair bit of new strategy.

As I mentioned earlier, I condensed the side rooms. I did this by both bringing down the ceiling and raising the floor. I also added platforms above the north and south exits of both of these rooms, providing additional safety to players entering from them. This makes them far less wide and open, and, hopefully, will see an increase in player foot traffic.

# 10/29/2020 (cont)
My other big task was lighting and texturing the map. In texturing, I tried to go for an old, industrial look, as the initial idea was an abandoned sewer. I didn't go for an exact palette, but I tried to contrast the a bright wall with a dark floor. John Romero's tip about changing textures when you change floor/ceiling height was one I took to heart, and I think my map is much better for it. Thinking about this rule is what got me to realize my map was too flat in the first place!

Lighting was less an exact science, and more about getting my map to look bright enough to not confuse players. I tried to eliminate all pockets of darkness, and let the shadows come naturally. Putting lights on opposite ends of pillars gave me some cool diagonal shadows, and the torches in the center have the effect of grounding the player in the space their in.

The very last thing I did was add ambient dripping water noises scattered around the map. I felt (and, honestly, still do...) a bit insecure about having a map with Aquatic in the name that didn't have any water in it, so I made sure to do this so that the theming would make sense. I would've liked to add a water section to the map, and if we had another week, I would, but also as I said before, I didn't want to make the map too sprawling, seeing as how no more than 4 people would play on it at a time. And in the end, level design is more important than theming. Maybe all the water dried up! It's an old sewer!

# 10/29/2020 (conclusion)
[Video Walkthrough](https://youtu.be/fCXOEeIYhaA)
The map is now done, after about 3 weeks of work on it. Overall, I am happy with the finished product. Now that I've got the basics down, I think I could make an even better map next time, maybe one with an totally asymmetrical layout. But still, I'm proud of Aquatic Arch. I'm just happy that it looks and feels like a Quake map, not someone learning the tools. Throughout the design process, I couldn't silence this nagging feeling that something was missing, and that it wasn't quite where I wanted it to be, but thanks to the changes I made yesterday, I don't have that feeling anymore. Here's to more, even better maps in the future!




