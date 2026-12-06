## GAME_PROGRAM-EX--4

## Attach Rifle with character mesh and implementation bullet spawn from Rifle

NAME: SYED SHAMSHEER ALI B

REG NO: 212225220114

## AIM:

To create an aiming system (attach and aim a rifle with a character) in Unreal Engine,you’re using a third-person character and a rifle skeletal mesh.

## Procedure:

1.Attach the Rifle to the Character
Import the Rifle Skeletal Mesh into Unreal Engine. Open your Character Blueprint (e.g., BP_ThirdPersonCharacter). In the Components tab: Add a Skeletal Mesh or Static Mesh component (name it Rifle). Set its Skeletal Mesh to your rifle asset.

2.Attach the Rifle to a socket on the character’s skeleton:
In the Rifle component, set the Parent Socket to something like hand_r (right hand socket).
manually attach in Event Graph:

```
Rifle->AttachToComponent(Mesh, FAttachmentTransformRules::SnapToTargetNotIncludingScale, "hand_rSocket");
```

3. Add Aiming Mechanism
Create a Boolean variable called IsAiming. Set up Input in Project Settings: Go to Edit > Project Settings > Input. Add an Action Mapping named Aim (e.g., Right Mouse Button).

4. Adjust Camera When Aiming
Add a Camera Boom and Follow Camera.

In Event Graph:

```
When IsAiming = true, zoom the camera in (FOV) and slightly shift it over the shoulder.
```

## Output:

<img width="1135" height="917" alt="444031574-3b5ae058-072c-4bc4-96ba-5374565482f6" src="https://github.com/user-attachments/assets/026e0482-8d8b-4051-ae02-b078362fbd15" />

<img width="1280" height="963" alt="444031641-8bb07417-9197-4bb5-9f05-c200cbc77c67" src="https://github.com/user-attachments/assets/a550647e-0c95-4027-8aee-8db776919e0b" />

## Result:

Attach Rifle with character mesh and implementation bullet spawn from Rifle is successfully done.
