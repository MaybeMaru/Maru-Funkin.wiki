# 1. Where To Create A Custom State

To create a custom state on Hscript, first create your hx state file on ``data/scripts/customStates``
For this example, lets create a simple state with a ``FlxSprite`` of a funny floating cat, we will call it ``keoiki.hx``

***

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
switchCustomState("keoiki", true); // First value is the custom state name, second value is if to skip the transition
```


# 4. How To Override A Hardcoded State