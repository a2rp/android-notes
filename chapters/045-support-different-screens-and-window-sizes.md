# Chapter 045 - Support Different Screens and Window Sizes

## Android screens are not one fixed size

Android apps can run on compact phones, large phones, tablets, foldables, desktop windows, and devices connected to external displays. The app should adapt to available window space, not assume one exact device model or screen orientation.

## Design for available space

Use flexible layouts and constraints rather than fixed pixel positions. For example, a narrow screen may show one pane at a time, while a wide window can show a list and its selected details side by side.

```text
Compact window: lesson list -> selected lesson screen
Expanded window: lesson list | selected lesson details
```

The content remains the same, but the arrangement uses available space differently.

## Use window size categories

Adaptive design libraries can classify a window as compact, medium, or expanded based on available width. Use the current window size to choose layout patterns, while keeping thresholds centralized and testable. A tablet can run in a narrow split-screen window, so device category alone is not enough.

Do not infer layout solely from device name. Measure the current app window.

## Support rotation and resizing

A user may rotate a phone, resize a freeform window, fold a device, or use split screen. Keep UI state separate from the arrangement so a layout can be rebuilt without losing meaningful user context.

## Insets and safe drawing areas

System bars, cutouts, gestures, and keyboard can occupy parts of the window. Use platform and Compose inset handling rather than hard-coded offsets. Test content near the top and bottom edges and ensure important controls are not obscured.

When a keyboard appears, forms should scroll or resize so the focused field and submit action remain reachable.

## Foldables and posture changes

A foldable can provide a hinge or fold that divides the display. Avoid placing a key action directly under a hinge. When supported by the product, use the separate areas for related content, such as a list on one side and detail on the other.

Support posture changes gracefully. Do not assume every large display is unfolded or flat.

## Test a matrix of widths

Test representative compact, medium, and expanded windows, including split-screen if relevant. Check:

- text wrapping and truncation;
- image scaling;
- navigation placement;
- form usability with the keyboard open;
- list and detail relationship;
- orientation or resize state restoration;
- controls around system insets.

## Questions with solved answers

### 1. Should layout depend only on phone or tablet device type?

No. The current window size and available space matter, including multi-window mode.

### 2. What layout can work on a compact screen and a wide screen?

A single-pane detail flow on compact space and a list-detail two-pane arrangement on wide space.

### 3. Why avoid fixed pixel positions?

Screen density and available dimensions differ, so fixed coordinates can overlap or leave unused space.

### 4. What should happen when the keyboard opens over a form?

The layout should keep the focused field and relevant actions visible, often by scrolling or resizing.

### 5. What should be considered for foldables?

Window size, fold posture, hinge location, and preserving UI state during posture changes.

## Exercises with solutions

### Exercise 1: Choose a wide layout

A task app has a list and details. How can it use expanded space?

**Solution:** Show the list in one pane and selected task details in a second pane, while retaining a one-pane navigation flow for compact windows.

### Exercise 2: Split-screen behavior

A tablet app assumes it always has the full display width. What issue can occur in split-screen?

**Solution:** Its actual window may be narrow despite running on a tablet, so controls can overflow or overlap. Adapt to current window dimensions.

### Exercise 3: Keyboard covers Save

A form's Save button is hidden when the keyboard opens. What should you change?

**Solution:** Make the form scrollable or adjust the layout for keyboard insets so the field and action remain reachable.

### Exercise 4: Find a fixed-size problem

A card has width 380 dp and overflows in a narrow window. What is a better approach?

**Solution:** Constrain it to available width with appropriate padding and use adaptive layout decisions instead of a fixed width assumption.

## Coding challenge: Choose a responsive course layout

### Task

Write pseudocode for a course screen that uses one pane in compact width and list-detail panes in expanded width. Preserve the selected course when the layout changes.

### Solved answer

```text
state: selectedCourseId
read current window width category
if width category is compact:
    if selectedCourseId is absent:
        show course list
    else:
        show selected course details with Back action
else:
    show course list in the leading pane
    show selected course details in the trailing pane
when a course is selected:
    set selectedCourseId
when window category changes:
    keep selectedCourseId and recompute the layout
```

The selection is state, while the arrangement adapts to available width. The selected identifier can be saved if it should survive Activity recreation.

## Chapter recap

- Adapt to current window size, not device labels alone.
- Use one-pane and multi-pane patterns according to available space.
- Account for insets, keyboard, resizing, rotation, and fold posture.
- Preserve meaningful state when the layout changes.
- Test representative compact, medium, and expanded windows.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
