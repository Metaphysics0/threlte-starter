<script lang="ts">
  import { useThrelte } from "@threlte/core";
  import { get } from "svelte/store";
  import * as THREE from "three";
  import { PointerLockControls } from "three/addons/controls/PointerLockControls.js";

  const { camera, renderer, scene, invalidate } = useThrelte();

  let controls: PointerLockControls;
  let velocity = new THREE.Vector3();
  let direction = new THREE.Vector3();

  const walkSpeed = 1000;
  const runSpeed = 1400;
  const speedLerpFactor = 8;
  let currentSpeed = walkSpeed;

  // Jump and gravity settings
  const jumpForce = 100; // higher = jump higher
  const gravity = 500; // higher = fall faster
  const groundLevel = 0; // adjust to match your scene's ground
  let verticalVelocity = 0;
  let isOnGround = true;

  const keyState = {
    forward: false,
    backward: false,
    left: false,
    right: false,
    shift: false,
    space: false,
  };

  function updateKeyState(code: string, pressed: boolean) {
    switch (code) {
      case "ArrowUp":
      case "KeyW":
        keyState.forward = pressed;
        break;
      case "ArrowLeft":
      case "KeyA":
        keyState.left = pressed;
        break;
      case "ArrowDown":
      case "KeyS":
        keyState.backward = pressed;
        break;
      case "ArrowRight":
      case "KeyD":
        keyState.right = pressed;
        break;
      case "ShiftLeft":
      case "ShiftRight":
        keyState.shift = pressed;
        break;
      case "Space":
        keyState.space = pressed;
        break;
    }
  }

  function onKeyDown(e: KeyboardEvent) {
    updateKeyState(e.code, true);
  }

  function onKeyUp(e: KeyboardEvent) {
    updateKeyState(e.code, false);
  }

  function enableControls() {
    controls.lock();
  }

  controls = new PointerLockControls(get(camera), renderer.domElement);
  scene.add(controls.object);

  const clock = new THREE.Clock();

  const update = () => {
    const delta = clock.getDelta();
    velocity.set(0, 0, 0);

    direction.z = Number(keyState.forward) - Number(keyState.backward);
    direction.x = Number(keyState.right) - Number(keyState.left);
    direction.normalize();

    // Lerp between walk and run speeds
    const targetSpeed = keyState.shift ? runSpeed : walkSpeed;
    currentSpeed +=
      (targetSpeed - currentSpeed) * Math.min(1, delta * speedLerpFactor);

    // Horizontal movement
    if (keyState.forward || keyState.backward)
      velocity.z -= direction.z * currentSpeed * delta;
    if (keyState.left || keyState.right)
      velocity.x -= direction.x * currentSpeed * delta;

    // Jump mechanics
    if (keyState.space && isOnGround) {
      verticalVelocity = jumpForce;
      isOnGround = false;
    }

    // Apply gravity
    verticalVelocity -= gravity * delta;

    // Update camera Y position
    const currentY = controls.object.position.y;
    const newY = currentY + verticalVelocity * delta;

    // Ground collision
    if (newY <= groundLevel) {
      controls.object.position.y = groundLevel;
      verticalVelocity = 0;
      isOnGround = true;
    } else {
      controls.object.position.y = newY;
    }

    // Apply horizontal movement
    controls.moveRight(-velocity.x * delta);
    controls.moveForward(-velocity.z * delta);

    invalidate();
    requestAnimationFrame(update);
  };

  update();
</script>

<svelte:document
  on:click={enableControls}
  on:keydown={onKeyDown}
  on:keyup={onKeyUp}
/>
