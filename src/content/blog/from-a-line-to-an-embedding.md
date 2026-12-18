---
title: "From a line to an embedding"
description: "How do you teach a computer what “something similar” means?"
date: "2026-11-04"
lastModified: "2026-12-18"
tags: ["ai", "embeddings", "geometry", "learning"]
author: "Rodrigo Sasaki"
lang: "en"
visibility: "published"
---

A regular walks into your café and asks for his usual black coffee. You tell him you used the last of his favorite beans ten minutes ago.

"That's all right," he says. "What have you got that's similar?"

You probably have an answer for him already. We make these comparisons almost instinctively. **How would a computer do it?**

<figure class="ew-plate">
  <a href="/images/embedding-walkthrough/01-cafe-counter.webp" aria-label="Open the café counter illustration at full size">
    <img src="/images/embedding-walkthrough/01-cafe-counter.webp" alt="A painted café counter with five drinks: orange juice, lemon juice, a black coffee, a latte, and a hazelnut latte." width="740" height="520" />
  </a>
  <figcaption>That's his usual coffee in the middle. Which of the other four drinks would you offer him?</figcaption>
</figure>

I don't know which drink you picked, but I'm fairly confident it wasn't the lemon juice.

## By the end of this post

You'll have built an embedding for a cup of coffee. You'll also be able to answer three questions.

- What's an [**embedding**](#a-nutty-coffee-can-have-citrus-notes-too), and why would you give a cup of coffee one?
- What does a [**vector** with 384 **dimensions**](#what-does-a-fourth-dimension-look-like) look like?
- What does [**cosine similarity**](#the-same-balance-at-a-different-intensity) measure, and what does it ignore?

## One question, one line

First, let me show you how easy it is to recommend the lemon juice.

The computer needs to know what his usual coffee tastes like. Let's start with something we can put a number on. How sweet is it?

Give each drink a score from 0 to 1, from no sweetness at all to the sweetest thing you can imagine. I'm making these numbers up. Feel free to disagree with my orange juice.

<figure class="ew-plate">
  <a class="ew-plate--light" href="/images/embedding-walkthrough/02-sweetness-line.svg" aria-label="Open the sweetness line at full size">
    <img src="/images/embedding-walkthrough/02-sweetness-line.svg" alt="How sweet is it? A horizontal line labeled sweetness, running from less at 0 to more at 1, with an arrow pointing toward more. Tick marks sit at 0, 0.1, 0.4, 0.6, 0.8 and 1. Illustrated drinks stand above the line, each with a short stem running down to its tick. Lemon juice and black coffee stand side by side at 0.1, their stems meeting at one point. The latte stands at 0.4, the hazelnut latte at 0.6 and the orange juice at 0.8." width="740" height="480" loading="lazy" />
  </a>
  <a class="ew-plate--dark" href="/images/embedding-walkthrough/02-sweetness-line-dark.svg" aria-label="Open the sweetness line at full size">
    <img src="/images/embedding-walkthrough/02-sweetness-line-dark.svg" alt="How sweet is it? A horizontal line labeled sweetness, running from less at 0 to more at 1, with an arrow pointing toward more. Tick marks sit at 0, 0.1, 0.4, 0.6, 0.8 and 1. Illustrated drinks stand above the line, each with a short stem running down to its tick. Lemon juice and black coffee stand side by side at 0.1, their stems meeting at one point. The latte stands at 0.4, the hazelnut latte at 0.6 and the orange juice at 0.8." width="740" height="480" loading="lazy" />
  </a>
  <figcaption>Each drink gets an address on the line. Two of them have the same address.</figcaption>
</figure>

Now we can ask the computer a much simpler question. Which of the four drinks we still have is closest to his usual coffee?

The coffee is at 0.1. So is the lemon juice. You can't get any closer than that.

And if he'd asked for something *just as sweet*, we'd have done a pretty good job.

You knew the lemon juice was a terrible idea before I'd given you a single number. It was obvious.

Now imagine I asked you to write the code for "obviously not the lemon juice."

We rarely get to see a computer be this dumb. Who's going to put a recommendation system on their café's website when all it knows about a drink is how sweet it is?

The trouble is that the coffee also tastes nutty. The lemon juice doesn't. Suppose we move the coffee a little to the right, say to 0.3, to get it away from the lemon juice. What have we just told the computer?

That the coffee got sweeter.

Put it back. We need somewhere else to put the nuttiness.

## Give nuttiness its own direction

Take a sheet of paper and draw the same line across the bottom. Start each drink at its old spot and move it **up** by how nutty it tastes.

The coffee gets a 0.6 for nuttiness. The lemon juice gets a 0. Before you look, where will they end up relative to each other?

<figure class="ew-plate">
  <a class="ew-plate--light" href="/images/embedding-walkthrough/03-nuttiness-map.svg" aria-label="Open the sweetness-and-nuttiness page at full size">
    <img src="/images/embedding-walkthrough/03-nuttiness-map.svg" alt="A page with sweetness running across and nuttiness running up, each from 0 to 1. Lemon juice sits at sweetness 0.1 and nuttiness 0, with black coffee directly above it at nuttiness 0.6. Orange juice sits at sweetness 0.8 and nuttiness 0. The latte sits at sweetness 0.4 and nuttiness 0.4, a little below the black coffee. The hazelnut latte sits at sweetness 0.6 and nuttiness 0.9." width="740" height="474" loading="lazy" />
  </a>
  <a class="ew-plate--dark" href="/images/embedding-walkthrough/03-nuttiness-map-dark.svg" aria-label="Open the sweetness-and-nuttiness page at full size">
    <img src="/images/embedding-walkthrough/03-nuttiness-map-dark.svg" alt="A page with sweetness running across and nuttiness running up, each from 0 to 1. Lemon juice sits at sweetness 0.1 and nuttiness 0, with black coffee directly above it at nuttiness 0.6. Orange juice sits at sweetness 0.8 and nuttiness 0. The latte sits at sweetness 0.4 and nuttiness 0.4, a little below the black coffee. The hazelnut latte sits at sweetness 0.6 and nuttiness 0.9." width="740" height="474" loading="lazy" />
  </a>
  <figcaption>Read across for sweetness and up for nuttiness. The coffee is still at 0.1 on the sweetness line.</figcaption>
</figure>

The coffee is directly above the lemon juice. We managed to separate them without making either of them any sweeter.

Ask the computer again. This time the closest drink to the black coffee is the latte.

I'd be much more comfortable serving that.

## A nutty coffee can have citrus notes, too

Then you remember a bag of beans you got from a different roaster. You brew a cup. It's just as sweet and just as nutty as his usual coffee, but this one has a bright, lemony finish.

Both coffees have the same address, `[0.1, 0.6]`.

See if you can move the new coffee toward the lemon juice while keeping it just as sweet and just as nutty as the first coffee.

<figure class="ew-piece" data-ew="coffee-placement">
  <a class="ew-fallback ew-plate--light" href="/images/embedding-walkthrough/03b-placement-experiment.svg" aria-label="Open the coffee placement experiment at full size">
    <img src="/images/embedding-walkthrough/03b-placement-experiment.svg" alt="A trial on the existing sweetness-and-nuttiness map. The original coffee stays at its nutty address. The new coffee's previous position is ghosted there. A guide arrow moves the new coffee toward lemon juice by lowering its nuttiness score, keeping sweetness unchanged. It is closer to lemon juice, but the map now calls it less nutty even though tasting says the coffees are equally nutty." width="740" height="474" loading="lazy" />
  </a>
  <a class="ew-fallback ew-plate--dark" href="/images/embedding-walkthrough/03b-placement-experiment-dark.svg" aria-label="Open the coffee placement experiment at full size">
    <img src="/images/embedding-walkthrough/03b-placement-experiment-dark.svg" alt="A trial on the existing sweetness-and-nuttiness map. The original coffee stays at its nutty address. The new coffee's previous position is ghosted there. A guide arrow moves the new coffee toward lemon juice by lowering its nuttiness score, keeping sweetness unchanged. It is closer to lemon juice, but the map now calls it less nutty even though tasting says the coffees are equally nutty." width="740" height="474" loading="lazy" />
  </a>
  <div class="ew-stage"></div>
  <figcaption id="ew-cap-coffee-placement">Try a few spots. Can you keep all three promises at once?</figcaption>
</figure>

Moving sideways changes the sweetness. Moving up or down changes the nuttiness. We've used up the whole sheet of paper.

By now you probably know what to do. Lay the paper on the floor. Let each drink rise off the page by how citrusy it tastes. Which of the two coffees will rise higher?

<figure class="ew-piece" data-ew="page-to-room">
  <a class="ew-fallback ew-plate--light" href="/images/embedding-walkthrough/04-citrus-space.svg" aria-label="Open the taste room at full size">
    <img src="/images/embedding-walkthrough/04-citrus-space.svg" alt="The taste map as a room. The sweetness-and-nuttiness page has become the floor. Every drink stands on its old spot and rises by how citrusy it tastes. The two black coffees share one spot on the floor, but the new coffee rises much higher, nearer the lemon juice." width="740" height="571" loading="lazy" />
  </a>
  <a class="ew-fallback ew-plate--dark" href="/images/embedding-walkthrough/04-citrus-space-dark.svg" aria-label="Open the taste room at full size">
    <img src="/images/embedding-walkthrough/04-citrus-space-dark.svg" alt="The taste map as a room. The sweetness-and-nuttiness page has become the floor. Every drink stands on its old spot and rises by how citrusy it tastes. The two black coffees share one spot on the floor, but the new coffee rises much higher, nearer the lemon juice." width="740" height="571" loading="lazy" />
  </a>
  <div class="ew-stage"></div>
  <figcaption id="ew-cap-page-to-room">Build the room, then turn it. Look at the spots on the floor under the two coffees.</figcaption>
</figure>

Look down from the ceiling and the coffees still share a spot. Look from the side and you can see the difference. The first coffee barely leaves the floor, at 0.1. The new one rises to 0.6.

Before you pour him a cup, ask the computer again. Which drink is closest to his usual coffee now?

**It still picks the latte.** Measure straight from his usual coffee to the latte and you get 0.37. To the new coffee, 0.50.

"How about a latte?"

"Oh, I always drink it black."

Did you wonder whether he'd want milk when you first looked at the picture?

Maybe you did. But remember, we never gave the computer a list of ingredients, and I don't think we should. We're trying to describe how the drinks taste.

To the computer, each drink is just a list of three numbers. The latte is `[0.4, 0.4, 0]`.

You slide the new coffee across the counter. He takes a sip. "That's the one."

We've just built an **embedding**. We gave each drink an address, and now the distance between two addresses tells us something about how alike the drinks taste.

The sweetness line was already one.

## What does a fourth dimension look like?

We've used up the room. I still have a question about the new coffee, though. How much body does it have? Tea feels thin in your mouth. A milkshake feels thick. Let's put our coffee halfway between them.

Here's its address before and after we asked that question.

```text
[0.1, 0.6, 0.6]
[0.1, 0.6, 0.6, 0.5]
```

Boom. We just added a fourth dimension.

I have no idea how to draw the fourth direction in that room. Luckily, the computer never had to draw the first three anyway.

And now something may have clicked. If I asked you how bitter the coffee was, where would you put your answer?

I bet you didn't even try to draw it. You'd just add a fifth number.

We can keep going. How floral does it smell? How silky does it feel? We can add a number for anything we want to compare, as long as we ask the same questions in the same order for every drink.

How many numbers do we need? Two were enough to tell the black coffee from the lemon juice. If we scored every flavor, aroma and texture in the World Coffee Research lexicon, we'd have 110 numbers for a single cup.[^flavor]

Give one embedding model the sentence "I always drink it black" and you get back 384 numbers. Another can give you as many as 4,096 for those same five words.[^dimensions]

We chose what to put in each spot for our drinks. The model learns what to put in each spot for a sentence. You can compare two of its lists without knowing what the 237th number means.

That list of numbers has a name. It's called a **vector**. Each position in the list corresponds to a **dimension**.

If you ask me for *the embedding of the coffee*, I'll give you the four-dimensional vector `[0.1, 0.6, 0.6, 0.5]`. Ask the first model for *the embedding of a sentence* and you'll get a 384-dimensional vector.

We left milk out of our list entirely. Here's something a little stranger. We can go to the trouble of measuring a difference and still manage to ignore it.

## The same balance, at a different intensity

Let's go back to three numbers so we can draw the answer. A customer likes a coffee we'll call *Gentle*. You've got two others for them to try, *Pronounced* and *Citrus-led*.

Which one tastes more like *Gentle*? Forget the numbers for a moment. Just look at the triangles.

<figure class="ew-plate">
  <a class="ew-plate--light" href="/images/embedding-walkthrough/05-taste-profiles.svg?v=8722e3e4" aria-label="Open the three coffee taste profiles at full size">
    <img src="/images/embedding-walkthrough/05-taste-profiles.svg?v=8722e3e4" alt="Three separate triangles on the same scale. Each shows sweetness at the top, nuttiness at lower left and citrus at lower right. Gentle (0.1, 0.3, 0.3) and Pronounced (0.2, 0.6, 0.6) have level bases. The base of Citrus-led (0.1, 0.2, 0.6) slopes down to the right." width="740" height="360" loading="lazy" />
  </a>
  <a class="ew-plate--dark" href="/images/embedding-walkthrough/05-taste-profiles-dark.svg?v=8f20f7f2" aria-label="Open the three coffee taste profiles at full size">
    <img src="/images/embedding-walkthrough/05-taste-profiles-dark.svg?v=8f20f7f2" alt="Three separate triangles on the same scale. Each shows sweetness at the top, nuttiness at lower left and citrus at lower right. Gentle (0.1, 0.3, 0.3) and Pronounced (0.2, 0.6, 0.6) have level bases. The base of Citrus-led (0.1, 0.2, 0.6) slopes down to the right." width="740" height="360" loading="lazy" />
  </a>
  <figcaption>Each triangle shows sweetness at the top, nuttiness on the left and citrus on the right.</figcaption>
</figure>

*Pronounced* is just a bigger version of *Gentle*. Twice the sweetness, twice the nuttiness, twice the citrus. Shrink its triangle by half and all three corners line up.

Now look at the bottom edge of *Citrus-led*. See how it slopes down toward the citrus corner? There's more citrus and less nuttiness than in *Gentle*. You can shrink that triangle all you like and the bottom edge will still slope.

So far we've used a ruler to find the nearest coffee. How would we get the computer to spot the two matching shapes you just saw?

Imagine a glass of water at `[0, 0, 0]`. Draw an arrow from the water to each coffee. If you double every number in a coffee's address, what happens to its arrow? Does it turn?

<figure class="ew-piece" data-ew="ruler-or-arrows">
  <a class="ew-fallback ew-plate--light" href="/images/embedding-walkthrough/06-taste-directions.svg" aria-label="Open the ruler-and-arrows figure at full size">
    <img src="/images/embedding-walkthrough/06-taste-directions.svg" alt="A view of three-part taste addresses with arrows from one start. The gentle and pronounced coffee profiles point in exactly the same direction, with the pronounced profile's arrow twice as long. The citrus-led profile points in a different direction. Small equal-sized coffee cups identify the destinations. Measured by straight-line nearness, the citrus-led cup is closer to the gentle one." width="740" height="590" loading="lazy" />
  </a>
  <a class="ew-fallback ew-plate--dark" href="/images/embedding-walkthrough/06-taste-directions-dark.svg" aria-label="Open the ruler-and-arrows figure at full size">
    <img src="/images/embedding-walkthrough/06-taste-directions-dark.svg" alt="A view of three-part taste addresses with arrows from one start. The gentle and pronounced coffee profiles point in exactly the same direction, with the pronounced profile's arrow twice as long. The citrus-led profile points in a different direction. Small equal-sized coffee cups identify the destinations. Measured by straight-line nearness, the citrus-led cup is closer to the gentle one." width="740" height="590" loading="lazy" />
  </a>
  <div class="ew-stage"></div>
  <figcaption id="ew-cap-ruler-or-arrows">Try the ruler, then draw the arrows. Make your cup stronger and watch which score stays put.</figcaption>
</figure>

The ruler picks *Citrus-led*. The other cup is so much stronger that it ends up farther away.

The arrows pick *Pronounced*. Its arrow is twice as long as the one for *Gentle* and points in exactly the same direction.

Comparing the directions of two arrows while ignoring their lengths is called **cosine similarity**. Arrows pointing the same way score 1. At a right angle they score 0. Point them in opposite directions and you get −1.[^cosine]

So *Pronounced* gets a perfect score. Now imagine the customer telling you, "What I liked about it was how gentle it was."

When the computer recommended lemon juice, we'd left an important difference out of the numbers. With *Pronounced*, the difference was right there in the numbers. We picked a way of comparing them that ignored it.

In the time it took you to look at that first picture, you'd already done both jobs. You'd picked out the differences between the drinks and decided which ones mattered to our regular.

## One last question

Imagine this was the first thing I'd asked you.

> I have a 384-dimensional embedding of a cup of coffee. I make a copy of the vector and double every number in it. What's the cosine similarity between the two vectors?

Somewhere between the lemon juice and the triangles, that became a four-word question.

**Did the arrow turn?**

No. It just got longer. The answer is **1**.

You just did geometry in 384 dimensions. And I didn't even show you the numbers.

## Notes and further reading

[^flavor]: [World Coffee Research's Sensory Lexicon](https://worldcoffeeresearch.org/resources/sensory-lexicon) gives tasters a reference for judging how intense each attribute is. The scores here are invented. You can [see the same coffee scored on three questions and on twelve](/images/embedding-walkthrough/04b-taste-shape.svg).

[^dimensions]: [all-MiniLM-L6-v2](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2) produces 384 numbers per sentence. With [Qwen3-Embedding-8B](https://huggingface.co/Qwen/Qwen3-Embedding-8B), you can choose a length from 32 to 4,096.

[^cosine]: For the gentle and citrus-led coffees, multiply matching numbers and add the products. You get `0.01 + 0.06 + 0.18 = 0.25`. Divide by the lengths of the two arrows, `0.436 × 0.640`, and you get about `0.90`. Straight-line distance favors the citrus-led cup, `0.32` against `0.44`. If all arrows have length 1, both comparisons rank the results in the same order. [Google illustrates the relationship between the two measures](https://developers.google.com/machine-learning/clustering/dnn-clustering/supervised-similarity).
