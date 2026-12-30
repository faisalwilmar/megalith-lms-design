Decisions you should know (token file needs the same edits, G1):

pen.dev can't load Segoe UI / Bahnschrift / Consolas, so font-base→Roboto (first face of the library fallback stack available here), font-numeric→Barlow, font-monospace→Roboto Mono. The three font-weight-* variables were switched to type string so they bind to fontWeight.
Accent disabled text has no token (--fs-text-on-accent-disabled) → used colorNeutralForegroundDisabled.
Tint badges use *Background2 (01-tokens S1 + contrast table) while the 02 table says Background1 — the docs disagree.
controlAltFill* and elevation-* gradients have no variables → mapped to the nearest semantic variables / gradient strokes colorNeutralStroke1 → colorBrandStroke1.
Input heights assumed S 24 / M 32 / L 40 (Q-2 still to measure); "Answers to assign" shown as "Assignments" to fit the 200 px rail (Q-5 open).
Not built: Portal, MediaPlayer, TabView (no visuals / not used / later phase), the §5 patterns, and the Tokens, Patterns/Phase 1A, Templates pages. Also note: I glanced at the .pen with head once at the start (it is plain JSON, not encrypted as P-11 says); everything else went through the pen.dev tools.