Today we'll begin to look at how we can add actual content to the game. We'll start off with a relatively simple topic - tasks.

***

Once again, I'll be starting off with a [blank template](https://github.com/pcr3w/Equilimod/wiki/Mod-outline) for my mod:
``` js
// register the mod directly
ModRegistry.registerMod(new Mod({
   // the smart name of the mod
   name : "Custom task",
   // the version to be displayed
   version : "1.0.0",
   // the author(s) of the mod
   author : "pcr3w",
   // a brief overview of the mod's purpose
   description : "An extremely basic mod to demonstrate registering custom tasks with Equilinox.",
   
   // run when the mod is initiated
   init : function() {
      // the rest of the code in this tutorial will be added to here
   }
}));
```

We can then begin to add our tasks using the static `TaskRegistry` class. I'll be adding a simple task that requires there to be five happy grass tufts in the world, rewarding the player with DP and the poppy plant. You can find all of the current requirements and rewards [here](https://github.com/pcr3w/Equilimod/wiki/Tasks-documentation).
```js
// run when the mod is initiated
init : function() {
   // actually registering the task is very simple
   TaskRegistry.registerTask({
      // we need a unique ID for the task - I'd recommend starting the ID with a number unique to your mod (666_)
      id : 6661,
      // you need to add a name so that people can recognise the task
      name : "Grass can be happy too",
      // a nice description can help to clarify the task
      description : "Have five happy grass tufts growing in the world.",
      // we don't want people to repeatedly complete this task
      repeatable : false,

      // as many requirements as you want can be added
      requirements : [
         // we just want grass to be happy
         new HappyEntityRequirement({
            // classification codes can target specific species (such as this), or more general categories
            classification : "png20",
            // the number of happy grass tufts :P
            count : 5,
            // how happy the grass has to be with its environment (50%)
            environmentFactor : 50,
            // whether the grass has to be fully grown
            fullyGrown : true
         })
      ],

      // you can also add as many rewards as you like
      rewards : [
         // give the player 250DP
         new CashReward(250),
         // give the player the poppy in the shop (it has an ID of 116)
         new ShopItemReward(116),
      ]
   });
}
```

When we then go into the game and create a new world, the task can be found in the task menu (at the back because its ID is greater than Equilinox's base tasks):
![](https://i.imgur.com/MbFKRqd.png)

Equilinox is clever and automatically locks tasks if they are given as a reward by another task, so I'll create a second task and link it to the first to demonstrate this:
```js
// this is added as a reward for the first task
new TaskUnlockReward([6662])
```
```js
TaskRegistry.registerTask({
   id : 6662,
   name : "Joyous poppies",
   description : "Have five happy poppies growing in the world.",
   repeatable : false,

   requirements : [
      new HappyEntityRequirement({
         classification : "pnf116",
         count : 5,
         environmentFactor : 50,
         fullyGrown : true
      })
   ],

   rewards : [
      new CashReward(1000)
   ]
});
```
As you can see, the second task has become linked to the first, and so cannot be accessed straight away.
![](https://i.imgur.com/jQay4iF.png)

***

I'd strongly encourage you to play around with creating a variety of different tasks. You can find the different requirements and rewards [here](https://github.com/pcr3w/Equilimod/wiki/Tasks-documentation), and the IDs of base game entities are on [a cheatsheet](https://github.com/pcr3w/Equilimod/wiki/Entity-ids).

The next part of these tutorials will be a lot longer, as we'll be covering creating your own entities. This is more involved due to the large number of things that entities can have.