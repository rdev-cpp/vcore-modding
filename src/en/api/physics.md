# Physics (`physics`)

2D physics (Box2D), raycasts, joints, colliders, and explosions.

## Raycasts & Overlaps

- `physics.raycast(ox, oy, dx, dy, dist)` -> `{ point_x, point_y, normal_x, normal_y, distance, game_object } | nil`
- `physics.raycast_all(ox, oy, dx, dy, dist)` -> `{ hit, ... }`
- `physics.overlap_circle(x, y, radius)` -> `{ GameObject, ... }`
- `physics.overlap_box(x, y, sx, sy, angle)` -> `{ GameObject, ... }`

## Explosions

- `physics.boom(x, y, reach, force)` (alias `physics.blast`) — triggers the native `Blast.Boom` explosion (damage, barrel chain reactions, fire, shattering, camera shake, scorch marks). No hard limits; base barrel reference values are `reach = 4.6` (radius in units) and `force = 260` (damage power passed to `Anatomy.Blast`, while knockback impulse is computed from `reach` and `rb.mass`).
- `physics.apply_explosion(x, y, radius, force, damage, fx)` — custom explosion with separate impulse, damage, and `fx` toggle.

## Bodies & Forces (`Rigidbody2D`)

- `physics.add_rigidbody(go, mass)` -> `Rigidbody2D`
- `physics.add_force(go, fx, fy, mode)` (`0` Force, `1` Impulse)
- `physics.add_torque(go, torque, mode)` (`0` Force, `1` Impulse)
- `physics.set_velocity(go, vx, vy)` / `physics.get_velocity(go)` -> `{ x, y }`
- `physics.set_angular_velocity(go, av)` / `physics.get_angular_velocity(go)` -> `number`
- `physics.set_mass(go, mass)` / `physics.get_mass(go)` -> `number`
- `physics.set_gravity_scale(go, scale)`
- `physics.set_kinematic(go, is_kinematic)`
- `physics.set_freeze_rotation(go, freeze)`
- `physics.get_gravity()` -> `{ x, y }` / `physics.set_gravity(x, y)`

## Colliders & Joints (`Joint2D`)

- `physics.create_box_collider(go, sx, sy, ox, oy)` -> `BoxCollider2D`
- `physics.create_circle_collider(go, radius, ox, oy)` -> `CircleCollider2D`
- `physics.set_trigger(go, is_trigger)`
- `physics.ignore_collision(goA, goB, ignore)`
- `physics.create_hinge(goA, goB, ax, ay, bx, by)` -> `HingeJoint2D`
- `physics.create_spring(goA, goB, distance, frequency, damping)` -> `SpringJoint2D`
- `physics.create_fixed_joint(goA, goB)` -> `FixedJoint2D`
- `physics.create_distance_joint(goA, goB, max_distance)` -> `DistanceJoint2D`
- `physics.create_wheel_joint(body_go, wheel_go, ax, ay, frequency, damping)` -> `WheelJoint2D`
- `physics.set_wheel_motor(wheel_joint, speed, max_torque)`
