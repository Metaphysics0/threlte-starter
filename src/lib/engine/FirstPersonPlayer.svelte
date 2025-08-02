<script lang="ts">
  import { useThrelte } from "@threlte/core";
  import { onMount } from "svelte";
  import { get } from "svelte/store";
  import * as THREE from "three";
  import { PointerLockControls } from "three/addons/controls/PointerLockControls.js";

  let controls: PointerLockControls;
  let velocity = new THREE.Vector3();
  let direction = new THREE.Vector3();

  const walkSpeed = 400;
  const runSpeed = 800;
  const speedLerpFactor = 8;
  let currentSpeed = walkSpeed;

  const keyState = {
    forward: false,
    backward: false,
    left: false,
    right: false,
    shift: false,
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

  onMount(() => {
    const { camera, renderer, scene, invalidate } = useThrelte();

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

      if (keyState.forward || keyState.backward)
        velocity.z -= direction.z * currentSpeed * delta;
      if (keyState.left || keyState.right)
        velocity.x -= direction.x * currentSpeed * delta;

      controls.moveRight(-velocity.x * delta);
      controls.moveForward(-velocity.z * delta);

      invalidate();
      requestAnimationFrame(update);
    };

    update();
  });
</script>

<svelte:document
  on:click={enableControls}
  on:keydown={onKeyDown}
  on:keyup={onKeyUp}
/>
