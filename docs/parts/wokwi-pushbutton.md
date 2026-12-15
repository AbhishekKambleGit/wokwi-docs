---
title: wokwi-pushbutton Reference
sidebar_label: wokwi-pushbutton
---

12mm Tactile Switch Button (momentary push button).

<wokwi-pushbutton />

## Pin names

| Name      | Description                   |
| --------- | ----------------------------- |
| 1.l / 1.r | First contact (left / right)  |
| 2.l / 2.r | Second contact (left / right) |

The push button has two set of pins (contacts), 1 and 2.
When the push button is pressed, it connects these two contacts, thus closing an electrical circuit.

Each contact has a pin of the left side of the push button, and another pin on the right side of the push button.
So pin `1.l` is the left pin for first contact, and `1.r` is the right pin for the first contact. Since both belong
to the same contact, they are always connected, even when the button is not pressed.

The following diagram illustrates the connections inside the pushbutton:

![Pushbutton connection diagram](wokwi-pushbutton-diagram.svg)

When working with Arduino, you'd usually connect one contact (e.g. `1.r` or `1.l`) to a digital pin and configure
that pin as `INPUT_PULLUP`, and the other contact (e.g. `2.r` or `2.l`) to the ground. The digital pin will read
`LOW` when you press the button, and `HIGH` when the button is not pressed.

## Attributes

| Name   | Description                        | Default value |
| ------ | ---------------------------------- | ------------- |
| color  | The color of the push button       | "red"         |
| xray   | Show internal wiring: "1" or ""    | ""            |
| label  | Text that appears below the button | ""            |
| key    | Keyboard shortcut for button       |               |
| bounce | Set to "0" to disable bouncing     | ""            |

### Defining a keyboard shortcut

You can use the "key" attribute to define a keyboard key that will control the button.
The key is only active when the simulation is running and the diagram has focus.

For example, suppose you defined "key" to "Q". Then, when you run the simulation,
pressing _Q_ in the keyboard will press the push button. The button will be kept
in pressed state as long as you keep pressing _Q_, and once you release the key,
the button will also be released.

You can define any alphanumerical keyboard shortcut (so English letters and numbers), and for letters,
the value of "key" is case insensitive (so "q" and "Q" mean the same).

You can also target some special keys, such as "Escape", "ArrowUp", "F8", " " (space), or "PageDown", but some keys
could be blocked by the browser (e.g. "F5" that refreshes the page).
The full list of key names can be found [here](https://developer.mozilla.org/en-US/docs/Web/API/KeyboardEvent/key/Key_Values).
Note the the special key names are case sensitive - so "Escape" will work, "escape" won't.

Firefox users: if the keyboard shortcuts don't work for you, please make sure that the "Search for text when you start typing" setting is disabled.

### Bouncing

When you press physical pushbutton, the circuit opens and closes tens or hundreds of times.
This phenomenon is called Bouncing. This happens because of the mechanical nature of pushbuttons:
when the metal contacts come together, there's a brief period when the contact isn't perfect, which
causes a series of rapid open/close transitions.

Wokwi simulates button bouncing by default. You can disable bouncing simulation by setting the
"bounce" attr to "0":

`{ "bounce": "0" }`

The bouncing simulation follows the behaviour described in "The Art of electronics" by Horowitz & Hill:

> When the switch is closed, the two contacts actually separate and reconnect, typically 10 to 100
> times over a period of about 1ms.

For example, [this project shows the difference between bouncing and non bouncing button](https://wokwi.com/projects/288681423014986248). It has two buttons connected to the same Arduino input pin:

- The blue button does not simulate bouncing. Pressing on it once will only print a single pair of "pressed" and "released" messages.
- The red button simulates bouncing. Pressing on it once will print multiple "pressed" and "released" messages.

### Stickiness

If you want the button to stay pressed, Ctrl-click it (Cmd-click on Mac). It will cause the button to stay pressed until the next click.
This is useful when you need multiple buttons pressed at the same time.

### Examples

| Result                                | Attrs                     |
| ------------------------------------- | ------------------------- |
| <wokwi-pushbutton color="green" />    | `{ "color": "green" }`    |
| <wokwi-pushbutton color="#FFFF00" />  | `{ "color": "#FFFF00" }`  |
| <wokwi-pushbutton label="Push me!" /> | `{ "label": "Push me!" }` |
| <wokwi-pushbutton xray="1" />         | `{ "xray": "1" }`         |

## Automation controls

The pushbutton can be controlled using [Automation Scenarios](../wokwi-ci/automation-scenarios). It exposes the following controls:

| Control | Type | Description                                    |
| ------- | ---- | ---------------------------------------------- |
| pressed | int  | Set to 1 to press the button, 0 to release it. |

The following example simulates a button press on "btn1" for 200ms:

```yaml
- set-control:
    part-id: btn1
    name: pressed
    value: 1
- delay: 200ms
- set-control:
    part-id: btn1
    name: pressed
    value: 0
```

## Simulator examples

- [Basic example: Arduino and pushbutton, active-high](https://wokwi.com/projects/397990618860958721)
- [Basic example: Arduino and pushbutton, active-low](https://wokwi.com/projects/397990611031240705)
- [Bounce vs non-bounce](https://wokwi.com/projects/288681423014986248)
- [Simon Game](https://wokwi.com/projects/344891334169985618) - A memory game with 4 push buttons
- [Diatonic Piano](https://wokwi.com/projects/291958456169005577) - A 8-note piano, use keys 1-8 to press the buttons and play the notes.
### Simulator examples

* [Basic example: Arduino and pushbutton, active-high](https://wokwi.com/projects/397990618860958721)
* [Basic example: Arduino and pushbutton, active-low](https://wokwi.com/projects/397990611031240705)
* [Bounce vs non-bounce](https://wokwi.com/projects/288681423014986248)
* [Simon Game](https://wokwi.com/projects/344891334169985618) — A memory game with 4 push buttons
* [Diatonic Piano](https://wokwi.com/projects/291958456169005577) — An 8-note piano; use keys 1–8 to press the buttons and play the notes

### Practice exercises

* **Q1:** [Blink an LED: ON for 1 second, OFF for 500 ms](https://wokwi.com/projects/483372019878023169)
* **Q2:** [LED ON only when motion is detected AND it is dark](https://wokwi.com/projects/483372318672978945)
* **Q3:** [LED ON only while the push button is pressed](https://wokwi.com/projects/483372399736317953)
* **Q4:** [Toggle an LED on each button press, with debouncing](https://wokwi.com/projects/483372522609543169)
* **Q5:** [4 LEDs run left to right, then back](https://wokwi.com/projects/483372602141963265)
* **Q6:** [Traffic light](https://wokwi.com/projects/483372435384766465)
* **Q7:** [Binary count 0 to 15 on 4 LEDs](https://wokwi.com/projects/483372558863023105)
* **Q8:** [Potentiometer ADC value and voltage](https://wokwi.com/projects/483372671617474561)
* **Q9:** [Automatic light with LDR](https://wokwi.com/projects/483372861316470785)
* **Q10:** [Temperature and humidity with DHT22](https://wokwi.com/projects/483373000200402945)
* **Q11:** [LED ON above 30 C, OFF below 28 C (NTC sensor on A0)](https://wokwi.com/projects/483372802535378945)
* **Q12:** [Beep a buzzer 3 times each time the button is pressed](https://wokwi.com/projects/483372908762454017)
* **Q13:** [Lamp ON/OFF through a relay using a push button](https://wokwi.com/projects/483373037939715073)
* **Q14:** [Servo to 0, 90 and 180 degrees, 1 second gap](https://wokwi.com/projects/483373200170201089)
* **Q15:** [Servo angle with potentiometer](https://wokwi.com/projects/483372273841099777)
* **Q16:** [Motion: LED + buzzer + message](https://wokwi.com/projects/483372414113346561)
* **Q17:** [Toggle LED with external interrupt](https://wokwi.com/projects/483372602181810177)
* **Q18:** [Fade an LED in and out](https://wokwi.com/projects/483372723733816321)
* **Q19:** [LED brightness with potentiometer](https://wokwi.com/projects/483372843396300801)
* **Q20:** [Potentiometer level bar (0 to 4 LEDs)](https://wokwi.com/projects/483372978402595841)
