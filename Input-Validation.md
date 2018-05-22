# Input Validation Philosophy and Strategy

Recommended reading:

- https://uxdesign.cc/forms-need-validation-2ecbccbacea1
- https://uxdesign.cc/design-better-forms-96fadca0f49c
- https://uxdesign.cc/alternatives-to-placeholder-text-13f430abc56f

## Principles
Movement is distracting. As much as possible, we'd like to avoid moving elements on the page.

Users aren't stupid. We should try to avoid overreacting to invalid inputs if they're probably on the way to a valid input.

Interrupting flow is annoying. We should try to give users validation information when it's relevant to what they _are_ thinking about, not what they _were_ thinking about.

Whenever moving elements on the page or changing the user's focused element, we should use animations to avoid losing context.

## Position Options
### Below the input
Pro:

- Hard to miss
- Doesn't require any user interaction

Con:

- Moves content below input down, then up when dismissed
    - **Mitigation** - always leave room below input for error to appear
        - Presumes max of 1 error at a time

### Tooltip
Pro: 

- Doesn't move content
- Can be made visible when input has focus and hidden when not relevant

Con:

- Without mousing over, only visible when input focused
    - **Partial mitigation** - show all outstanding tooltips on submit attempt

## Timing Options
Modifiers for any option:

- ... but show only the status icon/color, and hide the message until ...
- ... but only after _x_ seconds of inactivity
- ... but only after it was valid once

### Continuous

- Can be very aggressive without any modifiers

### On focus lost

- This counts on ease of shift-tab, a shortcut that (anecdotally) a lot of people don't know about

### On submit

- Also focus the first invalid input, which might be useful when hitting return whether this option is picked or not

## Marking Options

- Mark invalid only
    - Current pattern
    - No indication that validation was performed when everything is correct
- Mark invalid and valid
    - Can be very visually busy/distracting
- Mark valid only
    - No indication that inputs are invalid if they all are
