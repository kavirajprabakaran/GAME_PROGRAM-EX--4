# Ex.No: Attach Rifle with Character Mesh and Implement Bullet Spawn from Rifle
## NAME : KAVIRAJ P
## REG.NO : 212225230135
# 1. Aim

To attach a rifle weapon to a character skeletal mesh in Unreal Engine 5 and implement a bullet spawning mechanism using Blueprint scripting. The bullet should spawn from the rifle muzzle and move in the forward direction when the player presses the fire button.

## 2. Software Requirements

- Unreal Engine 5
- Blueprint Visual Scripting
- Third-Person Character Template
- Rifle 3D Model (FBX)
- Bullet Projectile Mesh

## 3. Introduction

Unreal Engine 5 provides a powerful system for creating interactive 3D games using Blueprint Visual Scripting. In shooting games, weapons must be properly attached to the player character, and bullets must be generated from the correct position.

In this experiment, a rifle is attached to the character's right hand using a socket. A socket is an attachment point created on a skeletal mesh or static mesh to position objects accurately.

A second socket called `MuzzleSocket` is created at the end of the rifle barrel. This socket determines the position and direction from which bullets are spawned.

The bullet firing mechanism is implemented using the Spawn Actor from Class node and Projectile Movement component. When the player presses the fire button, a bullet is generated from the rifle muzzle and moves forward.

## 4. Procedure

### Step 1: Create a Third-Person Project

1. Open Unreal Engine 5.
2. Select the Games category.
3. Choose the Third Person template.
4. Select Blueprint as the project type.
5. Enter a project name and click Create.
6. Open the project and locate the Third Person Character Blueprint.

### Step 2: Import the Rifle Model

1. Download a rifle 3D model in FBX format.
2. Open the Content Drawer in Unreal Engine.
3. Create a new folder named `Weapons`.
4. Click the Import button.
5. Select the downloaded rifle FBX file.
6. Configure the import settings and click Import All.
7. Open the imported rifle Static Mesh.
8. Check its size, orientation and position.

### Step 3: Create a Weapon Socket

1. Open the character's Skeletal Mesh.
2. Navigate to the Skeleton Tree.
3. Locate the right-hand bone, usually named `hand_r`.
4. Right-click the bone and select Add Socket.
5. Rename the socket as `WeaponSocket`.
6. Adjust its location and rotation to position the rifle correctly.
7. Save the changes.

### Step 4: Attach the Rifle to the Character

1. Open the Third Person Character Blueprint.
2. Select the Components panel.
3. Add a Static Mesh component named `Rifle`.
4. Assign the imported rifle mesh to the component.
5. Attach the Rifle component to the character's Mesh component.
6. Set the Parent Socket to `WeaponSocket`.
7. Adjust the relative location and rotation.
8. Compile and save the Blueprint.

Now the rifle will be attached to the character's right hand and will move along with the character.

### Step 5: Create the Muzzle Socket

1. Open the imported rifle Static Mesh.
2. Navigate to the Socket Manager.
3. Create a new socket named `MuzzleSocket`.
4. Position the socket at the tip of the rifle barrel.
5. Adjust its rotation so that its forward X-axis points outward from the barrel.
6. Save the Static Mesh.

This socket determines the exact location where the bullet will appear.

### Step 6: Create the Bullet Blueprint

1. Open the Content Drawer.
2. Create a new Blueprint Class.
3. Select Actor as the parent class.
4. Name the Blueprint `BP_Bullet`.
5. Open the Blueprint.
6. Add a Sphere Collision component as the root component.
7. Add a Static Mesh component and assign a small sphere mesh.
8. Add a Projectile Movement component.
9. Set Initial Speed to 3000.
10. Set Max Speed to 3000.
11. Configure collision settings to detect objects and targets.
12. Compile and save the Blueprint.

The Projectile Movement component controls the movement and speed of the bullet.

### Step 7: Implement Bullet Spawning

1. Open the Third Person Character Blueprint.
2. Navigate to the Event Graph.
3. Create a Fire input event.
4. Get the Rifle component.
5. Add the Get Socket Transform node.
6. Select `MuzzleSocket` as the socket name.
7. Connect the Rifle component to the Target input.
8. Add the Spawn Actor from Class node.
9. Select `BP_Bullet` as the class.
10. Connect the socket transform to the Spawn Transform input.
11. Connect the Fire execution event to the Spawn Actor node.
12. Compile and save the Blueprint.

When the player presses the fire button, the bullet will spawn at the muzzle socket location.

### Step 8: Configure Fire Input

1. Create an Input Action named `IA_Fire`.
2. Set its Value Type to Digital (Boolean).
3. Open the Input Mapping Context used by the character.
4. Add the `IA_Fire` action.
5. Assign the Left Mouse Button as the input key.
6. Open the Character Blueprint.
7. Add the `IA_Fire` event.
8. Connect its Started execution pin to the bullet spawning logic.
9. Compile and save.

## 5. Blueprint Logic

The following Blueprint node sequence is used to implement the firing mechanism:

**Fire Input → Get Rifle Component → Get Socket Transform (MuzzleSocket) → Spawn Actor from Class (BP_Bullet)**

The socket transform provides both the location and rotation of the rifle muzzle. This transform is passed to the Spawn Actor node to generate the bullet at the correct position and direction.

The Projectile Movement component automatically moves the spawned bullet according to its configured speed and direction.

## 6. Testing and Execution

1. Compile and save all Blueprints.
2. Click the Play button to start the game.
3. Check whether the rifle is correctly attached to the character's right hand.
4. Move the character and verify that the rifle follows the character.
5. Press the Left Mouse Button to fire.
6. Observe the bullet spawning from the rifle muzzle.
7. Check whether the bullet travels in the forward direction.
8. Repeat the process to verify the firing mechanism.

## 7. Expected Output

- The rifle is successfully attached to the character's right hand.
- The weapon remains attached while the character moves.
- The MuzzleSocket identifies the bullet spawning position.
- Bullets spawn from the rifle barrel when the player fires.
- The bullets move forward using the Projectile Movement component.
- The firing mechanism responds to the Left Mouse Button.

## 8. Applications

1. First-person shooter games.
2. Third-person shooting games.
3. Military training simulations.
4. Weapon simulation systems.
5. Target shooting games.
6. 3D action and adventure games.

## OUTPUT
<img width="2954" height="1440" alt="Gemini_Generated_Image_v9jhf6v9jhf6v9jh" src="https://github.com/user-attachments/assets/1f35eb62-0d8e-4625-8b43-98101625c549" />

<img width="839" height="556" alt="Screenshot 2026-12-04 135140" src="https://github.com/user-attachments/assets/7dd5f3f0-9990-4c8c-93af-ce6effb2cd20" />


## 9. Result

Thus, the rifle was successfully attached to the character skeletal mesh using sockets in Unreal Engine 5. The bullet spawning mechanism was implemented using Blueprint Visual Scripting, and bullets were generated from the rifle muzzle and moved in the forward direction using the Projectile Movement component.
