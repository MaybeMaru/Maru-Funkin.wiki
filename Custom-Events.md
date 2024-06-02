# 1. Event Basics

In the engine's chart editor you can select and place down events from the ``Events`` tab. <br />
Here you can select any event from the drop down, as well as edit the values of the current selected event. <br />
In-game the events will be called periodically, calling ``eventHit`` on the event's script and other running scripts with the event data.
To create these events a ``json`` file for each must be made in the ``data/events/`` folder, optionally accompanied by a ``hx`` script file that will be ran if the event is used in-game.

# 2. Event Json

```json
{
	"description": "This event has no description",
	"values": [],
	"image": "blankEvent"
}
```

## 2.1. Event Description (``description``)

This is the description used by the chart editor to tell the user what the event does.  
Make sure to have it detailed and formatted to tell the user exactly what the event and values do.

## 2.2 Event Values (``values``)

This is the array used to create the UI elements on the event tab.
Any value added here will be set as the default on the ``Chart Editor``.

### 2.2.1 Event Value Types

---

- `Bool`  

	Put `true` or `false`  .
	This will create a clickable checkbox.

- `String`  

	Put text and then add `""`'s around them.
	This will create a editable text box.

- `Number`  

	Put any number, like `3` or `0.2`.
	I would recommend using the string type for small floating point values.
	This will create a clickable numeric stepper that can be added and substracted from.

- `List`  

	Put down a `[]` with any of the default values that you need.
	This will create a drop down which you can select any item from.

### 2.2.2 Event Values Example

---

```json
{
    "values": [
        "hello world",
        ["dad", "bf", "gf"],
        true,
        1
    ]
}
```

## 2.3 Event Image (``image``)

This is the image used by the `ChartEditor` as a icon for the event this defaults to `"blankEvent"` and looks in `images\events` for the assets. 
The image size should be 40x40.

# 3. Event Script

The usual event script can look something like this  

```haxe
function eventHit(event) {
    if (event.name == 'example') {
		// code
    }
}
```

the variable `event` has three values  

- strumTime  

	the time that the event was called  

- name  

	the name of the event  

- values  

	an array containing all of the values inputted by the user in the `ChartEditor`

<sub><sub>Event Docs Wrighten by [BlueColorsin](https://github.com/BlueColorsin)</sub></sub>  
