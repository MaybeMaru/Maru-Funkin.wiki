# 1. Where To Create A Custom State

To create a custom state on Hscript, first create your hx state file on ``data/scripts/customStates``
For this example, lets create a simple state with a ``FlxSprite`` of a funny cat in the middle, we will call it ``keoiki.hx``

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

# 3. How To Enter A Custom State 
# 4. How To Override An Hardcoded State