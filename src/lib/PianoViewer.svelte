
<script>
    // Importiert die 3D-Leinwand von Threlte.
    import { Canvas, T } from '@threlte/core';

    // Importiert die Komponente zum Laden von GLB-Modellen.
    import { GLTF } from '@threlte/extras';

    // Speichert, ob das Klaviermodell fertig geladen wurde.
    let loaded = $state(false);

    // Speichert, ob beim Laden ein Fehler aufgetreten ist.
    let loadError = $state(false);
</script>

<!-- Äußerer Container für die gesamte 3D-Vorschau. -->
<div class="relative h-[500px] w-full overflow-hidden rounded-xl bg-[#181818]">

    <!-- Zeigt den Ladehinweis, solange das Modell geladen wird. -->
    {#if !loaded && !loadError}
        <div class="absolute inset-0 z-10 flex items-center justify-center text-[#c5a46d]">
            <!-- Text während des Ladevorgangs. -->
            Loading piano model...
        </div>
    {/if}

    <!-- Zeigt eine Fehlermeldung, falls das Modell nicht geladen werden kann. -->
    {#if loadError}
        <div class="absolute inset-0 z-10 flex items-center justify-center text-red-400">
            <!-- Fehlermeldung für den Benutzer. -->
            Could not load piano model.
        </div>
    {/if}

    <!-- Erstellt die 3D-Szene. -->
    <Canvas>

        <!-- Legt die Perspektivkamera und ihre Position fest. -->
        <T.PerspectiveCamera
            makeDefault
            position={[5, 4, 7]}
            fov={40}
        />

        <!-- Sorgt für eine gleichmäßige Grundbeleuchtung. -->
        <T.AmbientLight intensity={1.5} />

        <!-- Fügt eine gerichtete Lichtquelle hinzu. -->
        <T.DirectionalLight position={[5, 8, 5]} intensity={2} />

        <!-- Lädt das Grand-Piano-Modell aus dem static-Ordner. -->
        <GLTF
            url="/models/GrandPiano.glb"
            onload={() => loaded = true}
            onerror={() => loadError = true}
        />

    </Canvas>
</div>
