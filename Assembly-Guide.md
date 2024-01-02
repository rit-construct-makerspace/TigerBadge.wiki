# Learn to Solder

Before we begin, let's do a brief overview on how to solder. If you already know how to solder, you can skip to the next section.

## Definition

Soldering is the process of joining two pieces of metal by melting a lower temperature metal between them, forming both a mechanical and electrical connection. In electronics, we use soldering to connect together different electrical components to form a circuit. These circuits are usually built on a Printed Circuit Board, or PCB, which is a rigid board with copper connections and properly-sized spots for components to be soldered. You can think of a PCB like a bunch of wires smushed together and easier to work with.

## Solder and Iron

The metal used to solder is called solder. To avoid the confusion of having the noun and adverb share a name, the material is often referred to as solder wire, since solder is usually a thin solid wire. It is silver in appearance, and much more flexible than traditional copper wire you may be familiar with. Solder is available in a number of varieties, but here are the most important parameters to consider;
* Leaded vs. Lead Free: Lead is a very low melting temperature metal that doesn't oxidize as readily as other metals, making it ideal for soldering. The downside, of course, is that lead is harmful to humans. Nevertheless, tt was the primary material used in soldering up until the large 20th/early 21st century, where it was mostly phased out in favor of lead-free silver and tin-based solders. Lead-free solder performs slightly worse than leaded, but the hazards of lead do not outweigh its benefit. As a result, lead-free is used for nearly any application these days.
* Flux Core: Flux is a chemical that can be introduced when soldering to make cleaner, better-formed joints. It prevents oxidation and helps the liquid metal to flow. Flux can be applied in a paste/liquid/spray, but for convenience there is also solder that has flux already embedded in it. You will usually see it sold as flux core or rosin core solder. 
* Gauge: Solder size is measured similar to wire size, using a gauge system. The larger the gauge number, the smaller the wire. Smaller solder wire is easier to heat up, and provides finer control when getting into hard-to-reach places or soldering pins that are close together. The downside to small gauge solder is that you will have to use a lot of length of it to get the same amount of solder on a joint as you would with a larger wire.

Soldering is done using a tool called a soldering iron. This is a tool that looks like a scaled up pen, usually connected by a flexible cable to a control box. Let's go over a soldering iron's anatomy:
* Tip: At the front end of the iron is the tip, the tip of a soldering iron gets very hot, and conducts that heat to both the solder wire and the metal we are trying to solder to, to melt the solder and form a joint. Tips come in a variety of shapes and sizes, intended for different applications. In general, though, a finer point on your soldering iron will give you more control over where heat is applied, but will apply heat slower. The tip of a soldering iron can be changed out, usually by unscrewing them once cooled down fully. 
* Wand: The wand is the upper section of the soldering iron. The lower half of the wand is a section of metal that contains a heater and thermometer, to monitor the heat being applied. Above that will be a rubber or plastic grip, insulated from the heated section, where it is safe to grab the soldering iron.
* Base: While some irons will plug straight into the wall, higher-quality ones will usually have a base. The base connects the wand to the power outlets in the wall, and provides a way to set the temperature of the iron. The temperature of the iron is based on the style of solder and tip used, by the way.
* Stand/Cradle: The stand or cradle is a safe spot to put down the soldering iron, usually made of a cone of insulating material. Sometimes the stand is built right into the base of the iron. 
* Brass Sponge: When soldering, it is common for oxide to build up on the tip. This will make the tip turn from a solder silver color to more of a black and crusty color. To clean this off, most solder stands will have a brass sponge in them. This assortment of woven brass fibers will clean off the tip of a hot soldering iron when it is put in.

## Preparing to Solder

Before we get to soldering, we have a little setup to do;
1. Prep your work area. Before we begin, make sure you have everything you need to solder; the iron itself, solder, a temperature-resistant work surface cleared of any flammables, the actual parts you want to solder, and safety glasses. While safety glasses are not strictly needed, it is still recommended. Other hand tools, like pliers and flush cutters, will also come in handy while soldering. If you are soldering something complex, a jig or fixture to hold your parts in place may be useful too. When soldering, it is generally recommended to do it under or in front of a fume extractor, to pull away fumes from the solder and flux melting. 
2. Warm up the soldering iron. We will need to warm up our soldering iron to the proper temperature, determined by the type of solder used and the type of tip used. The solder itself usually gives a range, and then you want to be towards the upper end of that range for smaller tips, and the middle/lower end of that range for larger tips. Make sure the soldering iron is securely located inside of its stand while heating so it does not burn you or start a fire! 
3. Clean your iron. Oxide will have formed on the iron while heating up, use brass sponge to remove it to get back to shiny metal.
4. Tin your iron. Tinning is the process of applying some molten solder to the iron's tip, which will stop an oxide layer from forming and give more surface area for heat transfer to take place. Touch the tip of your solder to the tip of the iron, until a small dot of liquid solder sticks to the tip. Make sure to only hold the iron by the insulated part, and hold the solder 4-8" away from the tip to prevent burns. You want to apply enough solder to the tip that it forms a bubble, about 1/2 the size of a pea. If you get too much on there, use the brass sponge to remove it. Be careful if you put too much solder on, the liquid can drip off and is very hot. 

You are now set to solder! Depending on what kind of soldering you are doing, there are different steps to follow. There are two main "styles" of soldering in electronics, THT (Through-Hole-Technology, shortened to just "Through Hole"), and SMD (Surface-Mount-Device, shortened to just "Surface Mount"). Each of these are used to attach different sorts of components, and vary slightly. Let's go over each;

## Through-Hole Soldering
Through hole soldering is the older style of soldering, and is very common in the hobbyist world. As the name implies, the soldered legs or leads of a part are put through a hole in the PCB, and then solder is used to secure them inside that hole. This forms a much stronger connection than SMD, and is easier to do. 

To begin, align the part you want to solder with the holes in the PCB, and feed the pins through. For parts that have very long leads, like resistors or LEDs, you can bend the pins once through to hold the part in place. For parts with shorter pins, you will just need to hold it in place manually. 

Once aligned, touch your soldering iron to both the metal of the hole and the metal lead of the component at the same time. You don't want to touch with the extreme tip, but instead slightly up the iron, on the side of the cone. This will start to heat up the two parts. Remember this will make the component and board hot, so be careful where you touch!

While continuing contact, feed the tip of your solder wire in so that it is touching the iron. Let the solder at the tip melt, and when the joint is at the right temperature you will see the solder liquid be dragged in to form a volcano-shaped mound. Continue feeding solder in to form a solid joint, but not so much that it starts to form into a ball on the pin. Remove the iron, and let the joint cool. That's all there is to it! 

Here is a helpful diagram, courtesy of Sparkun, you can use as a reference; 
![image](https://github.com/rit-construct-makerspace/TigerBadge/assets/155474243/66f224cc-da1d-4644-9eb2-d2164f9767c1)
