## NOTE
If you dont want to add an escape key to your custom state, as an emergency exit you can press ``F4`` <br />
You can also press ``F5`` to restart the custom state to see any new changes


***


# 1. Where To Create A Custom State

To create a custom state on Hscript, first create your hx state file on ``data/scripts/customStates``
For this example, lets create a simple state with a ``FlxSprite`` of a funny floating cat, we will call it ``keoiki.hx``

<br />

![image](https://github.com/MaybeMaru/Maru-Funkin/assets/97055307/661f31f9-7dfa-47d0-a0ab-e43c3920279e)

# 2. How To Code A Custom State

For custom states you can use this simple custom state template script.
Remember to call the ``super_`` of each function as you would in haxe source coding.

```haxe
function create() {
    super_create();
}

function update(elapsed) {
    super_update(elapsed);
}

function stepHit(curStep) {
    super_stepHit(curStep);
}

function beatHit(curBeat) {
    super_beatHit(curBeat);
}

function sectionHit(curSection) {
    super_sectionHit(curSection);
}

function destroy() {
    super_destroy();
}
```

***

For example, my custom state will look like this:

```haxe
var keoiki:FlxSprite;

function create() {
    super_create();

    keoiki = new FlxSprite().loadImage("keoiki");
    keoiki.screenCenter();
    add(keoiki);
}

var timeElapsed:Float = 0;

function update(elapsed) {
    super_update(elapsed);
    
    timeElapsed += elapsed;
    keoiki.offset.y = Math.sin(timeElapsed) * 100;
}
```

# 3. How To Enter A Custom State 

Now that we have created our custom State, open up any song, skin, global, etc... script and write the following code:
```haxe
switchCustomState("keoiki", false); // First value is the custom state name, second value is if to skip the transition
```

Heres the final result:

<br />

![image](https://github.com/MaybeMaru/Maru-Funkin/assets/97055307/e87b4bd9-d701-4c6b-8f17-0cb2f98054df)

# 4. How To Override A Hardcoded State

Its quite easy to override a hardcoded state with a custom state. All you need to do is create a state script in for example ``data/scripts/states/menus/MainMenuState/``.

To replace the state just switch to the custom state as soon as the hardcoded state starts, like so:

```haxe
function stateCreate() {
    switchCustomState("keoiki", false);
}
```
