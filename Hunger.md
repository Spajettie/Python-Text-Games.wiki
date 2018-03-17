# Hunger
### First release - 3/16/18
### Type: Survival

***
**_This page is incomplete, but will expand as the program is developed._**

**Summary:**

Hunger is a simple survival game that anyone can play. The objective is simple: survive for as long as you can before you die. Includes:
* 7 different biomes
* 8 food choices

Hunger is a game of skill and luck. Every choice you make has an impact. Your life could end at any moment at the hands of mother nature. How long will you survive?

## Details
### Hunger
As you play Hunger, your HP bar, represented as hunger, will decrease, starting from 100%. It is your job to increase that and keep yourself from dying of starvation. The HP bar ticks down at 5% per day. Thus, it will take 20 days to starve, close to the approximation of 3 weeks (21 days) for a real human to starve. Because the HP bar counts for both health and hunger, you can lose points by other means.

### Biomes
There are 7 different environments. They are:
1. Forest
2. Savannah
3. Marsh
4. Desert
5. Taiga
6. Steppes
7. Rainforest
These biomes are the habitats of animals that you can hunt. Travelling between them takes two days, and as such, you will lose 10% health every time you travel. Staying in a biome for the day will not decrease your health. The "danger" notifier isn't representative of the actual hazard a biome possesses. Some biomes are easier than others.

>"While developing Hunger, I noticed a problem with the biomes. The desert biome was barely any use, because only one animal lived there, and the marsh biome was too easy, as the food in there couldn't attack. I came up with a new danger for the marsh: mosquitoes."

Mosquitoes are a danger in the marsh that make sure you cannot stock up on fish and game and survive for a long period. There is a 60% chance of being bitten by mosquitoes upon hunting in the marshes. These mosquitoes last for 7 days and deal 2 damage each time one day passes. While you lose 35 health in 7 days without mosquitoes, you lose 49 health in 7 days with mosquitoes. The damage seems insignificant, but it can quickly spell demise if no food is found to sustain the HP bar. The biomes will be balanced once the code has been compacted.

### Hunting
Hunting is one of the two options you can take to find food. When you choose to hunt, you lose an entire day. The animals you encounter on a hunt may change depending on which biome you are in. For example, you won't encounter a camel in the steppes, and you won't encounter a buffalo in the desert. There is more than one animal that can be hunted in a biome, with the exception of the desert. The animal that is found during a hunt is selected at random. Sometimes you won't find an animal at all, and you will starve for the day. Once you have found an animal, that animal has a chance of killing you. Small game and fish have their kill chance set to 0%. All the other animals, however, do have the ability to kill you and end your game right on the spot. Animals with a higher kill chance, such as buffalo, also give more HP. The steppe would be the best option to hunt at, because it has many animals, but 3/4 of those animals have the chance of killing you.

### Gathering
Gathering is the second option you can take to find food. If you choose not to hunt, you can instead choose to gather. Gathering also takes one day. Like hunting, you have a chance of not finding any berries at all and wasting a day. If you do find berries, they only restore 3 health. Also like hunting, there's a 2% chance of dying from poisonous berries. Berries can be found in every environment, including the desert, so it is a useful alternative if you do not want to die to a camel but don't want to skip a day.