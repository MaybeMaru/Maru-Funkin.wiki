# Custom States

## 1. Where to create a custom state

To create a custom state on Hscript, first create your hx state file on ``data/scripts/customStates``
For this example, lets create a simple state with a ``FlxSprite`` of a funny cat in the middle, we will call it ``keoiki.hx``

***

![image](https://github.com/MaybeMaru/Maru-Funkin/assets/97055307/661f31f9-7dfa-47d0-a0ab-e43c3920279e)

## 2. How to code a custom state

For custom states you use this simple custom state template script.
Remember that you MUST add the respective ``super_`` of each function as you would in haxe source coding.
```haxe

function create() {
    super_create();
}

function update(elapsed) {
    super_update(elapsed);
}

function stepHit(curStep) {
    super_stepHit();
}

function beatHit(curBeat) {
    super_beatHit();
}

function sectionHit(curSection) {
    super_sectionHit();
}

function destroy() {
    super_destroy();
}

/*
    CUSTOM STATE VARIABLES
*/

Parent // FlxState instance
add(object:Dynamic);
insert(position:Int, object:Dynamic);
remove(object:Dynamic);
```

## 3. How to enter a custom state1. 