# Frontend Interaction Design

Apply these defaults when designing, reviewing, or changing pages in both new and existing projects. Reuse the project's components and visual style, but flag unclear interactions even if other pages use them. Keep changes within the requested scope. Explicit product requirements, platform constraints, and accessibility needs take precedence.

## Controls and Text Selection

- Use native controls or accessible equivalents with keyboard support and visible focus. Make actions recognizable before hover. Show a pointer cursor over enabled buttons, disclosure summaries, and the entire clickable checkbox label.
- Apply `user-select: none` to buttons, interactive disclosure summaries (`<summary>`), and checkbox labels. Keep explanatory text and date inputs outside those regions so users can select and copy their contents. Verify date copying in supported browsers. If a native date picker prevents copying, provide the date as selectable text or offer a copy action.
- Make each checkbox and its label a single click or tap target. Activating either should toggle the checkbox exactly once. Highlight the entire target when checked and retain the checkmark so color isn't the only cue. Keep independent actions outside the label.

## Action Hierarchy and Layout

- Group solid primary buttons side by side. Use lighter, outlined buttons for secondary actions such as **Undo**, **Remove**, and **Settings**.
- Keep controls for the same task on one row. Align a clearly labeled **Save** button with the checkbox or input it applies to. Give it a recognizable button shape, not a small gray dot.
- Show status and progress together on one line. On narrow screens or at high zoom, let related groups wrap without clipping controls or separating them from their labels.

## Availability and Feedback

- Disable an action when a known prerequisite is missing. If the reason isn't obvious, explain it next to the control without relying on hover. Reenable the action as soon as the inputs, permissions, and request state allow it.
- When an action requires confirmation, show a confirmation dialog before making the change. Name the action and its consequence. Canceling must leave the data unchanged.
- Reflect local changes immediately. For asynchronous work, show a pending state or progress as soon as it starts and prevent duplicate submissions. Show a brief, accessible toast only after success.
- Keep server-side validation and authorization in place. If a request fails, preserve the user's input, explain the failure near the affected controls, and show how to recover.

For example, if a reminder requires a date, keep **Save** disabled until the date is valid. Show **Saving…** during the request. On failure, keep the date and allow another attempt if the prerequisites still hold.
