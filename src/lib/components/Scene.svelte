<script lang="ts">
  import { T } from "@threlte/core";
  import { Environment, interactivity } from "@threlte/extras";

  interactivity();
</script>

<T.DirectionalLight position={[0, 10, 10]} castShadow />

<T.GridHelper args={[100, 100]} position={[0, -2, 0]} />

<Environment
  url="https://dl.polyhaven.org/file/ph-assets/HDRIs/hdr/1k/rogland_clear_night_1k.hdr"
  isBackground
/>
