# Godot 3D third person
In this guide we will show you how to create a simple third person game in Godot. We will create a character that can move around in a 3D environment. We will also add a camera that follows the character around.

## Getting started
Before you can start creating a game in Godot you need to install Godot. You can download Godot from [godotengine.org](https://godotengine.org/).
After creating a new project in Godot you need to select the 3D scene. You can do this by clicking on the "3D Scene".

## Add ground
The first thing we need to do is to add a floor to the scene. You can do this by following this [guide](https://docs.godotengine.org/en/stable/getting_started/first_3d_game/01.game_setup.html#setting-up-the-playable-area).

After following the guide you can rename the nodes to your liking. Ultimately you should have a scene that looks like this:
![Ground scene](
    https://raw.githubusercontent.com/wiki/Coding-Pirates-2025/.github/Img/ground.png)

## Add character

Start by adding a `CharacterBody3D` in your `Main` node. The add a `CollisionShape3D` to the `CharacterBody3D` and set the shape to a `CapsuleShape3D`. You can do this by clicking on the `Shape` property in the inspector and selecting `New CapsuleShape3D`. You can then click on the `CapsuleShape3D` and set the `Radius` to `0.5` and the `Height` to `2`. Set the position of the `CollisionShape3D` to `0, 1, 0` (you do this under the transorm section in the inspector).

Now we can add a mesh to the character. You can do this by adding a `MeshInstance3D` to the `CharacterBody3D`. You can then add a `CapsuleMesh` to the `MeshInstance`. You can do this by clicking on the `Mesh` property in the inspector and selecting `New CapsuleMesh`. You can then click on the `CapsuleMesh` and set the `Radius` to `0.5` and the `Height` to `2`.

Now we can add a camera to the character. You can do this by adding a `Camera3D` to the `CharacterBody3D`. You can then set the position of the camera to `0, 2, 3` (you do this under the transorm section in the inspector). You can also set the rotation of the camera to `-20, 0, 0`. Feel free to experiment with the position and rotation of the camera to get the desired effect.

Now you should have something that looks like this:
![Character scene](https://raw.githubusercontent.com/wiki/Coding-Pirates-2025/.github/Img/game_state1.png)

## Add movement
Right now the character is static. We need to add some movement to the character. You can do this by adding a script to the `CharacterBody3D`. You can do this by right clicking on the `CharacterBody3D` and then selecting `Attach Script`. 
This will create a new script with a template for simple movement. The script should look like this:
```gd
extends CharacterBody3D


const SPEED = 5.0
const JUMP_VELOCITY = 4.5

# Get the gravity from the project settings to be synced with RigidBody nodes.
var gravity = ProjectSettings.get_setting("physics/3d/default_gravity")


func _physics_process(delta):
	# Add the gravity.
	if not is_on_floor():
		velocity.y -= gravity * delta

	# Handle Jump.
	if Input.is_action_just_pressed("ui_accept") and is_on_floor():
		velocity.y = JUMP_VELOCITY

	# Get the input direction and handle the movement/deceleration.
	# As good practice, you should replace UI actions with custom gameplay actions.
	var input_dir = Input.get_vector("ui_left", "ui_right", "ui_up", "ui_down")
	var direction = (transform.basis * Vector3(input_dir.x, 0, input_dir.y)).normalized()
	if direction:
		velocity.x = direction.x * SPEED
		velocity.z = direction.z * SPEED
	else:
		velocity.x = move_toward(velocity.x, 0, SPEED)
		velocity.z = move_toward(velocity.z, 0, SPEED)

	move_and_slide()
````
For now we will use the default movement script. You can experiment with the script to get the desired movement effect. The player can move around with the arrow keys and jump with the space key.

## Add environment
We will add some simple objects that the player can jump on.

Start by adding a new scene `Box.tscn`. Add a `StaticBody3D` to the `Box` and a `CollisionShape3D` to the `StaticBody3D`. Set the shape of the `CollisionShape3D` to a `BoxShape3D`. You can do this by clicking on the `Shape` property in the inspector and selecting `New BoxShape3D`. Now add a `MeshInstance3D` to the `Box` and set the mesh to a `BoxMesh`. You can do this by clicking on the `Mesh` property in the inspector and selecting `New BoxMesh`. There is no  need to change the size of the mesh or collision shape.

Now you can add the `Box` to the `Main` scene. You can do this by dragging the `Box` scene into the `Main` scene. You can then move the `Box` to the desired position. You can now change the size of the box by changing the `Scale` property in the inspector. You can also duplicate the `Box` scene to create more boxes. 

By changing the size and position of the boxes after adding them to the scene you simplify the process of creating a level. You can now create a simple level by adding boxes to the scene and moving them around.


## Camera movement
If you play the game now you might notice that we can't rotate the camera. This might be fine depending on the game you want to create. If you want to rotate the camera you can modify the player script to allow for camera rotation. You can do this by adding the following code to the player script:
```gd
func _input(event):
    if event is InputEventMouseMotion:
        rotation.y -= event.relative.x / sensitivity
        
        $PlayerCamera.rotation.x -= event.relative.y / sensitivity
        $PlayerCamera.rotation.x = clamp($PlayerCamera.rotation.x, deg_to_rad(-45), deg_to_rad(90))
```

and add the following line to the top of the script:
```gd
@export var sensitivity = 1000
```
This will allow you to set the sensitivity of the camera rotation in the inspector. You can experiment with the sensitivity variable to get the desired effect.


The script should look like this:
```gd
extends CharacterBody3D


const SPEED = 5.0
const JUMP_VELOCITY = 4.5

@export var sensitivity = 1000

# Get the gravity from the project settings to be synced with RigidBody nodes.
var gravity = ProjectSettings.get_setting("physics/3d/default_gravity")


func _physics_process(delta):
	# Add the gravity.
	if not is_on_floor():
		velocity.y -= gravity * delta

	# Handle Jump.
	if Input.is_action_just_pressed("ui_accept") and is_on_floor():
		velocity.y = JUMP_VELOCITY

	# Get the input direction and handle the movement/deceleration.
	# As good practice, you should replace UI actions with custom gameplay actions.
	var input_dir = Input.get_vector("ui_left", "ui_right", "ui_up", "ui_down")
	var direction = (transform.basis * Vector3(input_dir.x, 0, input_dir.y)).normalized()
	if direction:
		velocity.x = direction.x * SPEED
		velocity.z = direction.z * SPEED
	else:
		velocity.x = move_toward(velocity.x, 0, SPEED)
		velocity.z = move_toward(velocity.z, 0, SPEED)

	move_and_slide()

func _input(event):
	if event is InputEventMouseMotion:
		rotation.y -= event.relative.x / sensitivity
		
		$PlayerCamera.rotation.x -= event.relative.y / sensitivity
		$PlayerCamera.rotation.x = clamp($PlayerCamera.rotation.x, deg_to_rad(-45), deg_to_rad(15))

```
This script will allow you to rotate the camera around the character. You can experiment with the sensitivity variable to get the desired effect.

If you want to remove the cursor and make the game fullscreen you can add the following code to the `_ready` function in the player script:
```gd
func _ready():
	DisplayServer.window_set_mode(DisplayServer.WINDOW_MODE_FULLSCREEN)
	Input.set_mouse_mode(Input.MOUSE_MODE_HIDDEN)
```