## Design Choices

One of our most passionate contribution to the project was the complete implementation of the logic, assets, shaders, and overall design of the lobby. Inspired by games like Fall Guys, Fortnite, Roblox, and Rocket League, we aimed to create an interactive and engaging lobby where players could ready up their loadouts, skins, game settings, or practice skills. Our aspiration was to make the lobby unique and immersive, with a mysterious and space-themed atmosphere.

The initial design was the hardest part, as the game supported three starting configurations: random (requiring exactly four players), Team A, or Team B (each requiring exactly two players). We chose to create a futuristic airfield with a space shuttle as the central element. Drawing inspiration from the lore of Call of Duty Zombies' Aether storyline, we designed the shuttle to be holographic. As the game settings are met, death rays (inspired by the Zombies map Der Eisendrache) charge the hologram until it flies into the starting portal, effectively beginning the game. The shuttle and the outer ring of the lobby were inspired by the Terminal multiplayer map of Call of Duty: Infinite Warfare. The moon base design drew from the Black Ops 1 and Black Ops 3 Chronicles map "Moon." The portals were inspired by the Apothicon rituals portal from the Black Ops 3 Zombies map "Shadows of Evil," and the class plates were influenced by the symbols of the Kronorium, a language understood only by the Apothicons in the Aether storyline.

## Custom Assets

Additionally, we added numerous assets to enrich the lobby environment, making it feel less empty and more content-rich for players. Making a 3D third-person game feel populated is extremely challenging, as it requires a substantial number of structures and details to counteract the emptiness. We eventually created over 200,000 lines of code for assets alone, utilizing programs such as Adobe Photoshop and Blender (to generate electric effects), and MagicaVoxel to create "blocky" assets that complemented the game's rusty atmosphere.

The lobby is constructed with its own 3D node and scene, featuring multiple attached child nodes. These nodes can be broadly categorized as follows:
- GPUParticles3D: These nodes handle the particles, incorporating the desired shaders, animations, and particle effects.
- MeshInstances: These nodes represent 3D objects, each with their own polygonal trimesh static bodies to facilitate precise collision animations.
- Shaders: These nodes encompass visual and script shaders, managing the animations within the particles themselves.

## Space Shuttle Hologram

The space shuttle hologram shader uses a spatial shader type and is designed to create an unshaded, holographic effect. Key features of the shader include:

- Color and Emission Control: The shader uses a uniform color, along with emission and fresnel effect controls to create a glowing, holographic appearance.
- Grid Lines: The shader creates horizontal grid lines using two different frequencies controlled by lines1 and lines2 parameters.
- Animation: The grid lines are animated to move over time, giving the hologram a dynamic and futuristic look.
- Fresnel Effect: This effect is used to enhance the edges of the hologram, making it appear more three-dimensional and visually striking.
- Alpha Control: The final transparency of the hologram is adjusted to make it more or less transparent based on the desired effect.

## Portal Shaders

The portal shader (portal.tres) is designed to create an animated, otherworldly effect for portals in the game. It leverages various nodes and parameters to achieve a dynamic appearance:

- UV Manipulation: The shader manipulates UV coordinates to create a panning effect, giving the portal a sense of movement.
- Color Parameters: It includes parameters to control the portal's color and intensity, allowing for customization of the visual appearance.
- Texture Integration: The shader uses texture inputs to add complexity and detail to the portal surface.
- Smooth Transitions: Utilizing smoothstep functions, the shader creates soft, smooth transitions and blends between different parts of the portal texture.

## Thunder Shaders

*The necessary particles have been made in Adobe PhotoShop and Blender.
The thunder shader simulates electric beams or death rays, essential for creating intense and dramatic visual effects:

- Time-Based Animation: The shader uses the TIME variable to animate the electric beams, making them pulse and flicker dynamically.
- Texture Manipulation: It integrates specific textures to add detailed electric patterns to the beams.
- Color and Alpha Control: The shader allows for precise control over the color and transparency of the beams, ensuring they appear realistic and striking.
- Edge Enhancement: Techniques like the smoothstep function are used to enhance the edges of the beams, making them stand out more against the background.
