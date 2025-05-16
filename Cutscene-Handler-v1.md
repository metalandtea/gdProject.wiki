# Introduction
To create a scene manager(which holds all of the data required for scenes) you do this:
```js
my_scene_manager = new sceneCreate();
```
Now, you can edit the scenes like this:
```js
my_scene_manager.scenes = [
    // Put Actions here
];

//or

setScene(/*Your Scene Array Here*/);
```
scenes are comprised of actions; or little parts of the scene. Each action is just an array with the function as the 0th index, and each subsequent index a parameter of the function. For example, if we had some function `scnMyFunc(_my_var)` we set the scene to run it three times by saying:
```js
my_scene_manager.scenes = [
    [scnMyFunc, my_var1],
    [scnMyFunc, my_var2],
    [scnMyFunc, my_var3],
]
```

## Creating Scene Functions

for functions that only act once, you don't need to do any more than create a normal function.
```js
function myFunc(){
    //do something
}
```
However, for functions you want to run consistently(like a character moving) you need to set up your function like this!
```js
function myFunc(_time_in_frames){
    if initAction(time_in_frames){
        //Initialization code here. Things like variables you're going to use each step.
    }
    //Step event code. Will run on every single frame including the frame you initialize.
}
```

## Running your scenes
Before you can run the scenes you've built, you need to put this in the step event of your game or camera object
```js
with (my_scene_manager) {sceneRunner()}
```
where `my_scene_manager` is the scene manager you created with `new sceneCreate();` This isn't what runs the function. It's what sets it up so when you choose to run your scene, it can. This should go in the game or camera object you use, because it will be globally used.

Now, the next thing is to actually call the scene you want to run. It will run the scene starting from the first to the last item of scene.
```js
with scene_manager {startScene()}
```