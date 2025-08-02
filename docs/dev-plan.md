## **Development Workflow & First Steps**

### **Phase 1: First-Person Setup (Week 1)**

**1. Replace Static Camera with First-Person Controls**
- Install `@threlte/extras` first-person controls
- Replace your current perspective camera with a controllable first-person camera
- Add mouse look and WASD movement

**2. Set Up Basic Player Controller**
```svelte
<script>
  import { FirstPersonControls } from "@threlte/extras";
  // Replace your current camera setup
</script>

<T.PerspectiveCamera
  makeDefault
  position={[0, 1.7, 0]} // Eye level height
  fov={75}
>
  <FirstPersonControls />
</T.PerspectiveCamera>
```

### **Phase 2: Environment Foundation (Week 2-3)**

**3. Create the Starting Room Layout**
- Model or create basic geometry for Kino's starting room
- Use `<T.BoxGeometry>` for walls, floors, and basic structures
- Set up proper materials with textures

**4. Add Realistic Lighting**
```svelte
<!-- Replace basic lighting with atmospheric setup -->
<T.AmbientLight intensity={0.1} color="#4a4a4a" />
<T.PointLight position={[0, 3, 0]} intensity={1} color="#ffbb7a" castShadow />
<!-- Add multiple point lights for each room area -->
```

### **Phase 3: 3D Models & Assets (Week 3-4)**

**5. Integrate 3D Models**
- Use `@threlte/extras` GLTF loader for complex models
- Create/find models for:
  - Room architecture (stairs, balconies, etc.)
  - Furniture and props
  - Weapons
  - Zombie characters

```svelte
<script>
  import { GLTF } from "@threlte/extras";
</script>

<GLTF url="/models/kino-room.gltf" />
```

### **Phase 4: Physics & Collision (Week 4-5)**

**6. Set Up Collision Detection**
- Use your installed Rapier physics engine
- Add invisible collision boxes for walls and boundaries
- Implement player collision with environment

```svelte
<script>
  import { RigidBody, Collider } from "@threlte/rapier";
</script>

<!-- Invisible wall colliders -->
<RigidBody type="fixed">
  <Collider shape="cuboid" args={[5, 3, 0.1]} />
  <T.Mesh position={[0, 1.5, -5]}>
    <!-- Your wall geometry -->
  </T.Mesh>
</RigidBody>
```

### **Phase 5: Game Mechanics (Week 5+)**

**7. Player Movement & Interaction**
- Implement jumping, crouching
- Add interaction system for doors, switches
- Create inventory/weapon system

**8. Add Zombies & AI**
- Create zombie models with basic AI
- Implement pathfinding using Rapier
- Add health/damage systems

## **Immediate Next Steps (This Weekend):**

1. **Start with First-Person Controls**
   - Replace your current camera setup
   - Test movement and mouse look
   - Adjust movement speed and sensitivity

2. **Build the First Room**
   - Create basic walls using `<T.BoxGeometry>`
   - Add a floor and ceiling
   - Position everything to scale

3. **Add Better Lighting**
   - Remove the basic directional light
   - Add ambient + point lights for atmosphere
   - Enable shadows properly

## **Recommended File Structure:**

```
src/lib/
├── components/
│   ├── Scene.svelte (main scene)
│   ├── Player.svelte (first-person controller)
│   ├── Environment.svelte (room geometry)
│   ├── Lighting.svelte (lighting setup)
│   └── Zombie.svelte (enemy logic)
├── stores/
│   ├── gameState.js (health, ammo, etc.)
│   └── input.js (keyboard/mouse handling)
└── assets/
    ├── models/ (GLTF files)
    ├── textures/ (images)
    └── sounds/ (audio files)
```

## **Key Resources to Study:**

- **Threlte Documentation**: Focus on `FirstPersonControls`, `GLTF`, and physics
- **Kino der Toten Reference**: Study layout videos/maps for accurate recreation
- **Three.js Fundamentals**: Understanding cameras, lighting, and materials

## **Pro Tips for First-Time Game Dev:**

1. **Start Simple**: Get basic movement working before adding complex features
2. **Test Frequently**: Run your game every few changes to catch issues early
3. **Use Placeholder Assets**: Focus on functionality before beautiful models
4. **Plan Your Coordinate System**: Establish units (1 unit = 1 meter) early
5. **Version Control**: Commit working versions frequently

Would you like me to help you implement any of these specific steps, starting with the first-person camera controls?