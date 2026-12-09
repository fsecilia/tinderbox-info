# Tinderbox public information

This repository contains public policy documents for Tinderbox. It does not contain the game, its source code, payment services, or user accounts.

## Publication

In the public GitHub repository, select Settings → Pages → Deploy from a branch → `main` → `/(root)`. The empty `.nojekyll` file disables Jekyll. No build process or custom domain is required. Use the actual HTTPS URL reported by Pages in Play Console and the application.

## Policy maintenance

Update the privacy policy when data handling, service providers, or applicable disclosure requirements change. Update its date when revising the policy; do not tie it to application release numbers.

Before publication, confirm the support retention and access practices described in the policy. GitHub Support's confirmation of the proposed hosting use is pending. Automatic protection is enabled; the optional protection telemetry setting is not visible in the console. Do not infer that telemetry is disabled. Update the policy and Data safety declaration if the actual settings or data practices change.

## Third-party notices

The `licenses/` directory contains individual notices and a static index. Preserve upstream notice files verbatim where available. Include the applicable notices in each distributed application; the website is a convenient additional copy. Keep historical notices online when they still apply to older releases. There is no independent license version counter.

The set is not a completed distribution audit. Artery Font Format and Resource notices are copied from the supplied working copy. SDL's primary notice, HIDAPI's BSD license (one of its offered license choices), and yuv2rgb's notice are copied from SDL 3.4.18. The stb_image MIT alternative, miniz public-domain statement, and SunPro math notice are taken verbatim from `src/video/stb_image.h`, `src/video/miniz.h`, and `src/libm/e_atan2.c` respectively; the latter is included conservatively even if a platform uses its system math library. The Digitalt notice combines the font's embedded license metadata with the full SIL Open Font License 1.1 text from the local Inkscape license documentation. The original upstream Digitalt license file was not supplied. The generated atlas is a modified OFL font named TinderboxSans, derived from Digitalt. Its notice retains the original copyright and Reserved Font Name declaration. Verify SDL's effective platform build and compiler runtime libraries against the actual release artifact before treating this set as complete. The license index is the public destination for the application’s Third-Party Licenses button.
