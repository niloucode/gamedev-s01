# GameJam Final Submission - Render Showcase
Video Link: https://drive.google.com/file/d/1bR-8Zura2q63qp5WJ_qwSIEjrzZgcOpc/view?usp=sharing

# Short Description
A chilly, dark, and warm winter night. Delicately made to display the calm aesthetic of a Christmas night. Made in Unity using custom light, skyboxes, terrain, and external assets. A Merry Christmas to you!

# Technical Design

## Skybox

A custom Skybox was utilized to make the sky; reflecting a dark, almost black sky. This was done so the scene reads clearly as night time, and so the lights in the scene stand out against the darkness.

## Spotlights

Houses in the scene contain light to show life living inside the houses, it radiates from outside. The warm light against the dark sky gives the scene a cozy feeling, and it tells the player the houses are lived in rather than empty.

## Directional Lights

The scene utilized a subtle, moon-light directional light as a soft addition to the scene, rather than a completely absent light. Without it the objects would be pure silhouettes, so the soft light keeps the shapes readable while the scene stays dark.

## Particles

A particle generator generated snow-like particles falling from the sky, with varying sizes and falling velocities. The variation was important because uniform particles look fake and repetitive; different sizes and speeds create a sense of depth and make the snowfall feel more natural. It also adds movement to an otherwise still scene.

## Post-Processing Effects

Used the Universal Render Pipeline. Together with a Global Volume, I was able to configure visual settings like bloom, vignette, and motion blur. Bloom makes the house lights glow so they feel like real light sources, vignette darkens the edges of the screen to draw focus toward the center and add to the night time mood, and motion blur softens movement to make the scene feel smoother.
