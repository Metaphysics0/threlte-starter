<script>
  import Scene from "$lib/components/Scene.svelte";
  import FirstPersonPlayer from "$lib/engine/FirstPersonPlayer.svelte";
  import { Canvas } from "@threlte/core";
</script>

<Canvas>
  <FirstPersonPlayer />
  <Scene />
</Canvas>
