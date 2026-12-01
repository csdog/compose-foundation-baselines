# Popover screenshot baselines

The Compose Desktop Popover is shown open in the light and dark Nova appearances.
The current pair uses the repository's bundled Geist fonts through a fixed
Fontconfig configuration. Both local passes produced byte-identical PNGs.

The captures use the Compose JVM Roborazzi fixture on Linux under Xvfb.
[Capture source](https://github.com/csdog/compose-foundation/commit/dec3520)
and [independent GitHub Actions capture](https://github.com/csdog/compose-foundation/actions/runs/46577241683).

The accompanying shadcn images show the upstream Base UI / Nova example at the
revision recorded in the reference provenance. The upstream example includes
form fields. The Compose Desktop fixture shows the panel title and description.
