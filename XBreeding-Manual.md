# Objective
This brief guide is written to help you to get your desired clones using the [XBreeding](https://alierum.github.io/) web application.

# First of all
You need the game [RUST](https://rust.facepunch.com/) of FacePunch. I do not have any relation with them, I am just an enthusiast of the game.

Your goal is to achieve an optimal combination of genes in your clones to maximise your yield depending on where you base is, if you use fertiliser, temperature, water, etc.

There are six types of crops. Potatoes, pumpkins, and corns will nourish you. Berries (blue, red, green, white, and yellow) are mainly used to make teas. And hemp, which you will sell at the Bandit Camp for scrap.

# Collecting seeds
Next, you will need seeds. Many. 
Depending on how lucky you are, you will need about 30 seeds, although 15 seed may give you also good results. Of course the seeds have to be the same type for crossing genes. Even berries have to be of the same colour.

> **Tip:** You can eat potatoes, pumpkins, corns, and berries to get more seeds. Or even plant the exceeding clones to get more (keeping at least one specimen of each gene combination. Do not loose diversity).

# First clones
Once you have your seeds, you have to plant them in a planter. Provide light and water for them to grow. Farming techniques is [RUST](https://rust.facepunch.com/) exceeds the scope of this guide. Have a look a the [Resources](#Resources) linked at the bottom of the page.

There are 6 stages in the plants growth. _Seedling_, _Sapling_, _Crossbreed_, _Mature_, _Fruiting_, _Ripe_ and _Dying_. Initially your seeds will be in the _Seedling_ stage, then _Sapling_ where you can collect your berries and hemp clones (be careful to select **take clone** instead of **harvest**). The rest of crops allow collecting clones in the _Fruiting_ stage.

> **Tip:** Since berries and hemp clones can be collected **before** the _Crossbreed_ stage, you can fill a whole planter with seeds. On the contrary, potato, pumpkin, and corn seeds must be placed in the four corners of a big planter to avoid spoiling its genes (you can collected them only **after** the _Crossbreed_ stage).

# Using the XBreeding web application

The web application can be found at: <https://alierum.github.io>.

The version 0.61.1 of XBreeding presents the following user interface.

screenshot

Usually you will be following these steps: 

1. If you are going to conduct more than one experiment simultaneously (lets say blue berries and potatoes) and have more than one browser's tab open, it is recommendable to name each **Experiment** to avoid confusion. Believe me, it happens.

2. Copy your **Clones** in the box at the right of the screen. I recommend writing them in a text editor, for example notepad, and then copy and paste them in your browser. For clarity you should type one chromosome (6 genes) per line, although they can be all in the same text line.
If the border of the box turns red, there must be something wrong. You missed a gene or used a character different from G, Y, H, X, or W.

3. Select the desired **Target** or leave all the sliders to 0. Selecting a target will _improve_ the speed of the calculation. Usually you will go for **H=0**, **Y=3**, **G=3**. If the summation were different from 6 or 0, the border of the filter box would be red and you would not be able to perform the calculation later.

4. Select in the **Filters** if application will show you results including **X** or **W** genes in case your desired goal cannot be achieved. X can be useful, W not really. Selecting X and/or W will _worsen_ the speed of the calculation.

5. Press the **Calculate** button. If there is no red frames in the input boxes, the calculation process will start and you will be informed about the progress and the number of combinations being calculated.

6. Once the calculation ends, up to 25 results will be shown. Each result is enclosed in a blue frame (a planter), the parents are shown at the corner of each planter (where you should place it) and the offspring (the resulting clone) is in the centre surrounded by a yellow border. You should first plant the parents and after all of them achieve the _Crossbreed_ stage, you will plant *any* clone whose genes *will be replaced* by the genes in the result shown. See the [Examples](#Examples). Be careful selecting which clone you use to be modified. 

Results are ordered according to the desired results, although some results could have the same valuation, so check at least the first 5 results. If your desired target was possible to achieve with your clones, there will be shown in the centre of the result, lucky you! If not, there exist the possibility of going further and select one result to perform the next iteration, see the [Example 2](#Example-2).

# From the app to the planter

Now is time of making the actual crossbreeding experiment. 

1. Select a large planter box, be sure that there are enough water on it (at least 4000 ml), and that there is a ceiling light on it (or there is not roof at all, sunlight takes more time because of night time, but it would work).
2. Plant the four parent clones in each corner. 
3. Wait for **all** the four parent clones to reach the _Crossbreed_ stage.
4. Plant any other clone (of the same type: potato, blue berry, etc.) in the centre of the large planter box. Its genes will be replaced.
5. Do not touch anything and wait for this destination clone to reach the _Crossbreed_ stage. 
6. If everything was correct, the desired genes are now in the destination clone. 
7. Just pick the destination clone in the centre of the planter (**take clone**) when possible.

> **Tip:** Once the destination clone in the centre of the planter reaches the _Crossbreed_ stage (and gets its new genes), the four parents can be safely collected.

# Examples

## Example 1

![example1_1](https://user-images.githubusercontent.com/68448089/110825061-ee9cf800-8293-11eb-9d65-0f42a8ad62cf.png)

![example1_2](https://user-images.githubusercontent.com/68448089/110825187-12603e00-8294-11eb-8be4-4862e11c59d8.png)

work in progress

## Example 2

![example2_1](https://user-images.githubusercontent.com/68448089/110825234-1e4c0000-8294-11eb-9492-3129f22493ec.png)

![example2_2](https://user-images.githubusercontent.com/68448089/110825238-2015c380-8294-11eb-8b3d-dae57440d652.png)

![example2_3](https://user-images.githubusercontent.com/68448089/110825241-21df8700-8294-11eb-89f8-221af489e13d.png)

![example2_4](https://user-images.githubusercontent.com/68448089/110825247-2310b400-8294-11eb-898e-4e648a52f46f.png)

work in progress

# Resources

[Rust](https://rust.facepunch.com/)

[Ultimate Cross Breeding Guide (new/updated)](https://www.youtube.com/watch?v=WQ0ixceBZwA)

[The Complete Watering Guide (Automatic Sprinklers)](https://www.youtube.com/watch?v=X7oxG2A4oCM)

[Farming 2.0 Advice to fellow farmers](https://www.reddit.com/r/playrust/comments/fvmhuu/farming_20_advice_to_fellow_farmers/)


