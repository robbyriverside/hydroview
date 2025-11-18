# Hydroview Build Prompt (Flutter Web)

Use this prompt when generating or regenerating the Hydroview web experience so the results remain consistent and Flutter-specific.

## Product Overview
- Hydroview is a single-screen Flutter web app that visualizes a hydraulic pump filling and draining a tank.
- The user controls fluid flow via two large valve-like buttons: **Pump** (left) and **Leak** (right). Both can run simultaneously.
- The central red pump body expands vertically with the current fluid level.

## Technical Guardrails
- Must be implemented in Flutter (Material or custom widgets) targeting web.
- Keep everything in a single-page experience; no routing.
- Prefer declarative layout widgets (e.g., `LayoutBuilder`, `Stack`, `Column`) with responsive sizing so the UI scales on desktop and tablet.
- Provide clear state management (simple `StatefulWidget` + `setState` is fine) and avoid external dependencies beyond Flutter SDK defaults.

## Layout
1. **Background:** full-screen container with a dark industrial palette (#0c1018 base) plus subtle animated steam/smoke overlay (e.g., gently moving gradients or shaders).
2. **Pump assembly:** centered vertically, comprised of a bright red rectangular piston with metallic casing. Use light/dark shading to imply depth.
3. **Control buttons:** circular or hexagonal valve-inspired buttons positioned left/right of the pump at equal height. Size them large enough for desktop touch targets (min 96px).
4. **Status indicators:** include text or icon labels under each button (“Pump” / “Leak”) and an optional numeric readout showing current fluid percentage (0–100%).

## Visual Style Requirements
- Pump body: glossy red with highlights; animate vertical scaling to show pressure changes.
- Buttons: mimic physical valves—add inner shadows, rim lighting, and rotation or glow when active.
- Depth cues: use drop shadows to lift elements off the background; subtle parallax steam clouds drifting slowly.
- Micro FX: emit tiny steam puffs near the pump cap when pressure changes; particles can be simple fading circles.

## Interactivity & States
- **Pump button**
  - Toggle between *Idle* and *Pumping* states.
  - When pumping: play looping hiss audio (optional), animate button to appear pressed/rotated, and increase fluid level smoothly.
- **Leak button**
  - Toggle between *Sealed* and *Leaking*.
  - When leaking: animate drip or small particle, reduce fluid level smoothly, and visually show an "open" valve state.
- Buttons should visually differentiate active/inactive states (color shift, glow, or rotation) and include accessibility-friendly text.

## Physics Model
- Maintain a `double fluidLevel` between 0.0 and 1.0.
- Pump increases level at +0.15 units/second (clamp to 1.0). Leak decreases level at -0.10 units/second (clamp to 0.0).
- When both run simultaneously, apply both deltas in the same tick so the net effect is +0.05 units/second.
- Update via `Ticker`/`AnimationController` or `Timer.periodic` with ~60 FPS for smooth animation.
- Reflect level changes in:
  - Pump height/scale
  - Optional gauge/indicator bar on the right side
  - Steam intensity (more steam when pressure increases rapidly)

## Startup Sequence
1. On load display only the animated background for ~1 second.
2. Fade in pump silhouette (low opacity).
3. Animate buttons and pump into place with a translucent “ghost” effect, then solidify to full opacity.
4. Begin idle loop (light steam pulses) until the user interacts.

## Sound & Feedback (Optional but encouraged)
- Short hiss when pump starts, fade out when stopping.
- Soft drip or alarm tone when leak is active.
- Provide graceful degradation: if audio is unavailable, still visualize the effect.

## Implementation Tips
- Encapsulate pump, buttons, and background into separate widgets for readability.
- Use `AnimatedContainer`, `AnimatedOpacity`, or `TweenAnimationBuilder` for smooth transitions.
- Document each state (idle, pumping, leaking, both) in comments so future contributors can extend behavior.
- Ensure the experience runs at 60 FPS on modern browsers; avoid heavyweight effects that block the UI thread.

Following these guidelines should keep Hydroview builds visually rich, Flutter-native, and consistent.
