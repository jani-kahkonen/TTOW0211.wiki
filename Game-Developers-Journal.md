# Game Developers Journal

## Table of contents

* Pre-course assignments
  * Pre-course assignment PCA1
  * Pre-course assignment PCA2
  * Pre-course assignment PCA3
  * Pre-course assignment PCA4
* Game design assignments
  * Assignment 1
  * Assignment 2
  * Assignment 3
  * Assignment 4
  * Game idea development
* Lectures
  * Lecture game project experiences
  * Lecture manuscripting, synopsis
  * Lecture game design & post-mortem analysis
  * Lecture commercial game production
  * Lecture game graphics
  * Lecture game graphics
  * Lecture game project execution
* Project
  * Week 1
  * Week 2
  * Week 3
  * Week 4
  * Week 5
  * Week 6
  * Self evaluation

## Pre-course assignments

### Pre-course assignment PCA1

Game development experience:

I have a little experience in game development. (C/C++ and OpenGL)

Game development role:

Programmer.

### Pre-course assignment PCA2

**1. What is GameObject? Where is it used?**

	A GameObject is a container; you add pieces to the GameObject container to make it into a character,
	a light, a tree, a sound, or whatever else you would like it to be. Each piece you add is called a component.
	
**2. What is Prefab for and how do you make one?**

	A Prefab is asset type that allows you to store a GameObject object complete with components and properties.
	The prefab acts as a template from which you can create new object instances in the scene.
	
**3. What are some main differences and similarities between Hierarchy and Scene view.**

	The Hierarchy window contains a list of every GameObject (referred to in this guide as an “object”) in the current Scene.
	Some of these are direct instances of Asset files (like 3D models), and others are instances of Prefabs, which are custom
	objects that make up most of your game. As objects are added and removed in the Scene, they will appear and disappear from
	the Hierarchy as well.
	
	The Scene View is your interactive view into the world you are creating. You will use the Scene View to select and position
	scenery, characters, cameras, lights, and all other types of Game Object. Being able to Select, manipulate and modify objects
	in the Scene View.
	
**4. While moving a GameObject on scene view, what difference does Global and Local axis have? When would you need to change the axis?**

	Global coordinates are world coordinates and local coordinates are object coordinates. Local axes changes when you rotate.
	
**5. All GameObjects have one default component, what is it?**

	By default, all GameObjects automatically have a Transform Component.
	
**6. How can you make a variable to be adjustable from the Unity Editor in a script?**

	Declare a variable as public.

**7. What is Rigidbody and How would you get a rigidbody component from a GameObject in a script?**

	Control of an object's position through physics simulation.
	
	function Start () {
		var rb = GetComponent.<Rigidbody>();
	}

**8. Find out what does Time.deltaTime do in a script?**

	The time in seconds it took to complete the last frame (Read Only).

### Pre-course assignment PCA3

[Roll-a-Ball](http://student.labranet.jamk.fi/~H9575/Game%20development/Roll%20a%20Ball/)

### Pre-course assignment PCA4

#### Game ideas

**First-person shooter**

The players spawn in an arena and fight each other with a variety of weapons and vehicles found in the map, the player with the most kills at the end of the round wins.

**Third-person shooter**

The player join either the terrorist team or the counter-terrorist team. Each team attempts to complete their mission objective and/or eliminate the opposing team.

**Role-playing**

The player is a fictional character that completes a series of quests or reach the conclusion of a storyline in a virtual world.

**Survival**

The player start game with minimal resources, in a hostile, open-world environment, and require them to collect resources, craft tools, weapons, and shelter, and survive as long as possible.

**Real-time strategy**

The player uses resources to build units and defeat an opponent.

#### Mind maps

* [Role-playing](http://student.labranet.jamk.fi/~H9575/Game%20development/role-playing.png)
* [Survival](http://student.labranet.jamk.fi/~H9575/Game%20development/survival.png)

## Game design assignments

* Assignment 1: [Game developers journal](https://github.com/jani-kahkonen/TTOW0211/wiki/Game-Developers-Journal)
* Assignment 2: [Game evaluation](https://github.com/jani-kahkonen/TTOW0211/wiki/Game-evaluation)
* Assignment 3: [Game design document](https://github.com/JAMK-GameDev/game-development-project-2017-korpimetsagames/wiki/Game-Design-Document)
* Assignment 4: [Post-mortem analysis](https://github.com/jani-kahkonen/TTOW0211/wiki/Post-mortem-analysis)
* [Game idea development](https://github.com/jani-kahkonen/TTOW0211/wiki/Game-idea-development)

## Lectures

### Lecture game project experiences

**Lecture: Game project experiences**

**Lecturer: Dmitri Z**

Make a game ready for releasing before establishing your company.

### Lecture manuscripting, synopsis

**Lecture: Manuscripting, synopsis**

**Lecturer: Ilari Miikkulainen**

* Story
* Characters
* Protagonist
* Antagonist

### Lecture game design & post-mortem analysis

**Lecture: Game Design & Post-mortem Analysis**

**Lecturer: Klaus Kääriäinen**

#### How to make a good game

* Fanbase before release.
* Proper core loop.
* Polished features.

#### Post-mortem

* Was the game a hit?
* What made the game especially good?
* What is especially bad in this game?
* How does it differentiate from other games?
* What should they have done differently?

#### Gunnheim:

Costs: 124200e

Sales: 12000e

Result: -112200e

#### Hypersensitive bob

Costs: 55200e

Sales: 2800e

Result: -52400e

### Lecture commercial game production

**Lecture: Commercial game production***

**Lecturer: Mikko Tyni**

#### Concept

Game concept should have at least the following information:

* Title
* Platform, Genre, Audience, Market
* Business model (premium / F2P)
* Game pillars
* Core loops (repetitive parts of gameplay)
* Session & play-through time

#### Pre-production

* Research, inspiration, benchmark, analysis
* Documentation
* Pipelines, architecture
* Standards, conventions, tests
		
#### Production

Production is divided to milestones:

* Milestones provide leverage and allow progress tracking.
* Milestones are greenlighted and upon approval, developer receives MS payment.

Vertical Slice (= 10-15 minutes demo of "final game"):

* Pros: Enables early marketing and press coverage as game appears "complete"
* Cons: To achieve VS target, in many cases throw-away code and assets need to be made and it easily sidetracks priorities on project level.

Production ends in Beta.

#### Release

Community operation is important nowadays.

#### Development team

Traditional setup has lead programmer, lead artist etc...

### Lecture game graphics

**Lecture: Game Graphics**

**Lecturer: Mikko Tyni**

**Objects**

* Consist of polygons/faces that in turn are divided into triangles, edges and vertices.

**Textures**

* Objects can have different materials that are either procedural or bitmaps.

**Mesh**

* Collection of polygons.

**Tiling**

* Texture is repeated multiple times on 3D surface.

**Pivot**

* Point around which the movement and rotation of the model takes place.

**Polygon count**

* Number of triangles on the object.

**Level of detail**

* More low-detail versions of the object can be used when it's seen further away.

### Lecture game graphics

**Lecture: Game Graphics**

**Lecturer: Mikko Tyni**

#### Modeling techniques

Polygonal modeling is the classic and most used modeling style in games. In polygonal or box modeling, the mesh is built "outwards" by extruding and subdiving.

#### Bones, rigs and skinning

Objects can be animated using bones which are attached to certain vertices of the mesh, this is called skinning. Usually multiple bones influence the same vertices with different intensity - a process known as weighting. The skeleton configuration and setting up animation controllers is called rigging.

#### Animation

Animation takes place by moving and rotating bones over the timeline and manipulating their movement curves. Kinematics systems are used to simulate movement chains (FK & IK), e.g. shoulder to hand.

#### Texturing

Texturing is creation of texture maps.
Different texture types include e.g. Diffuse, Normal, Alpha and Specular maps.

#### Rendering

Rendering is the computation of the final picture where the entire 3D scene's geometry, texture and shading information are combined.

#### Game art

* Concept art
* In-game art
* Animation
* UI art
* Marketing art
* Motion graphics

### Lecture game project execution

**Lecture: game project execution**

**Lecturer: Mikko Tyni**

#### Publisher

Publisher is not needed, but provides marketing muscle.

#### Free to play

* Leading business model in gaming.
* Over 90% of all mobile games revenue in 2016.
* Minimal barrier of entry for the user.

#### Development of free to play game

* Minimum Viable Product.
* Game should be released to market as fast as actual production is just a portion of its life span.

#### Soft launch

* Game is released for test markets.
* Purpose of the Soft Launch is to gather data.

#### Hard launch

* Release of the game to all markets.
* Localized versions for all market-relevant languages.
* Digital marketplace featuring.
* Advertising.
* Youtubers.
* Press coverage.
* Paid downloads.
* Active community.

#### Servicing

Most modern mobile game life span can be divided to Production & Live phases. During Live phase the game is regularly updated and new content released.

#### Development teams

Modern mobile game development has its roots in Agile/Lean driven thinking. Ideal of small, highly autonomous expert teams without rigid hierarchy "6 guys, 6 months" mentality.

#### Marketing

* Mobile game marketing is centered on User Acquisition.
* Paid installs help provide initial chart boost.

#### Mobile game Art

##### Challenges

* Variety of devies.
* Optimazation.
* Localization friendly design.

##### UI/UX design

* UI: looks.
* UX: functionality.

##### 2D art

Usually high-res raster images based on vector art.
	
##### 3D art

* Multi-channel texturing is costy.
* Texture memory optimization.
* Alphas should be avoided.
* Polygon resolution practically has no hard limits. Hero assets usually 5k-10k triangles.

#### Free to play 101

* Game is provided as a service.
* Players expect game to provide fresh content and genuine progression.

#### Core loop

* Should always be free

#### Retention

Retention: User returning to the game after 1st/Nth playing session. Only by high retention monetization can happen.

## Project work

We officially started the game project on 13.3.

Link to the project repository: [game-development-project-2017-korpimetsagames](https://github.com/JAMK-GameDev/game-development-project-2017-korpimetsagames)

### Week 1

13.3 - 19.3

In week 1, I learned how to create a terrain from an image and how it is imported into Unity3D. We used a 16-bit raw image format in the heightmap. Heightmap is a raster image used to store values, such as surface elevation data, for display in 3D computer graphics.

**Tasks**

* Terrain from heightmap

* Pathfinding

**References**

* [Introduction to Heightmaps](https://unity3d.com/learn/tutorials/topics/graphics/terrain-introduction-heightmaps)

### Week 2

20.3 - 26.3

In week 2, I created player falling functionality and night time scene. Later i found the enhanced FPSWalker script that replaced our default FPSController. An enhanced version of the FPSWalker allows for both walking and running, the capability of detecting falling, sliding down slopes and anti-Bump code that eliminates irritating "bump" you get when trying to walk down moderately inclined slopes when using the default script.

**Tasks**

* Player falling

* Night time scene

* Day and night cycle

**References**

* [FPSWalkerEnhanced](http://wiki.unity3d.com/index.php?title=FPSWalkerEnhanced)

### Week 3

27.3 - 2.4

In week 3, I learned how to make light image effects with Unity3D. I found sun shafts image effect script in the Unity standard assets. The Sun Shafts image effect simulates the radial light scattering (also known as sun shafts, volumetric lights or god rays image effect) that arises when a very bright light source is partly obscured.

**Tasks**

* Light effects

**Examples**

* [Light effects](http://student.labranet.jamk.fi/~H9575/Game%20development/Isolation/light.png)

**References**

* [Sun shafts](https://docs.unity3d.com/es/current/Manual/script-SunShafts.html)

### Week 4

3.4 - 9.4

In week 4, I learned how to create foggy and blurry image effects with Unity3D engine to give the illusion of being underwater environment. I found bloom and blur image effect scripts in the Unity3D standard assets, which I used with underwater script to create illusion of being underwater environment.

**Tasks**

* Underwater effects

**Examples**

* [Underwater effects](http://student.labranet.jamk.fi/~H9575/Game%20development/Isolation/underwater.png)

**References**

* [Bloom](https://docs.unity3d.com/550/Documentation/Manual/script-Bloom.html)

* [Blur](https://docs.unity3d.com/540/Documentation/Manual/script-Blur.html)

* [Underwater Script](http://wiki.unity3d.com/index.php?title=Underwater_Script)

### Week 5

10.4 - 16.4

In week 5, I learned how to create 3D models and how to apply different materials and textures to the models with Blender. Textures are used to change the visual appearance of our mesh by mapping colours and patterns onto its surfaces. Materials are used to determine how our object will react to any light sources.

**Tasks**

* Cabin model

**Examples**

* [Cabin floorplan](http://student.labranet.jamk.fi/~H9575/Game%20development/Isolation/cabin_floorplan.png)

* [Cabin](http://student.labranet.jamk.fi/~H9575/Game%20development/Isolation/cabin.png)

**References**

* [Blender Tutorial Series - Building a House](https://www.youtube.com/watch?v=nVqzu4JGwx0)

### Week 6

17.4 - 24.4

In week 6, I created the drowning functionality for player. Also i did some adjustments to the light and the fog settings to make the atmosphere look and feel more realistic. I created normal and specular maps for the cabin 3D model so that the cabin would look more realistic.

**Tasks**

* Drowning functionality

* Light adjustments

* Fog adjustments

**Examples**

* [Normal map](http://student.labranet.jamk.fi/~H9575/Game%20development/Isolation/normal.png)

* [Specular map](http://student.labranet.jamk.fi/~H9575/Game%20development/Isolation/specular.png)

**References**

* [Normal map](https://docs.unity3d.com/Manual/StandardShaderMaterialParameterNormalMap.html)

* [Specular map](https://docs.unity3d.com/Manual/shader-NormalSpecular.html)

### Self evaluation

My main roles in the project were:

**Programmer**

My role as a programmer focused mainly on creating graphic effects such as atmospheric and underwater effects. I had no previous experience of the game development in the Unity3D.

**Artist**

My role as an artist focused mainly on 3d modeling (Cabin model) and 2d texturing (Cabin textures). I had no previous experience in 3D modeling in the Blender.

**Things that I learned:**

* Unity3D
* Blender
* Graphical effects (darkness, light, bloom, blur)
* 3D modeling
* 2D textures (height, normal, specular)
* Project skills

**=> Total working hours ~185h**

**=> Grade suggestion: 5**