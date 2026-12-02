
<script>
    // Importiert die 3D-Leinwand und die Threlte-Komponenten.
    import { Canvas, T } from '@threlte/core';

    // Importiert das GLB-Modell und die Kamerasteuerung.
    import { GLTF, OrbitControls } from '@threlte/extras';

    // Speichert, ob das Klaviermodell fertig geladen wurde.
    let loaded = $state(false);

    // Speichert, ob ein Ladefehler aufgetreten ist.
    let loadError = $state(false);
</script>

<!-- Erstellt den äußeren Bereich der 3D-Vorschau. -->
<div class="relative h-[500px] w-full overflow-hidden rounded-xl bg-[#181818]">

    <!-- Zeigt den Ladehinweis, solange das Modell geladen wird. -->
    {#if !loaded && !loadError}
        <div class="absolute inset-0 z-10 flex items-center justify-center text-[#c5a46d]">
            <!-- Zeigt den Ladetext an. -->
            Loading piano model...
        </div>
    {/if}

    <!-- Zeigt eine Fehlermeldung, falls das Modell nicht geladen werden kann. -->
    {#if loadError}
        <div class="absolute inset-0 z-10 flex items-center justify-center text-red-400">
            <!-- Informiert über den Ladefehler. -->
            Could not load piano model.
        </div>
    {/if}

    <!-- Erstellt die 3D-Szene. -->
    <Canvas>

        <!-- Erstellt die Perspektivkamera. -->
        <T.PerspectiveCamera
            makeDefault
            position={[5, 4, 7]}
            fov={40}
        >
            <!-- Ermöglicht das Drehen und Zoomen mit der Maus. -->
            <OrbitControls
                enableDamping
                enableZoom
                enableRotate
                enablePan={false}
                minDistance={4}
                maxDistance={15}
            />
        </T.PerspectiveCamera>

        <!-- Fügt eine gleichmäßige Grundbeleuchtung hinzu. -->
        <T.AmbientLight intensity={1.5} />

        <!-- Fügt eine gerichtete Lichtquelle hinzu. -->
        <T.DirectionalLight position={[5, 8, 5]} intensity={2} />

        <!-- Lädt das Klaviermodell aus dem static-Ordner. -->
        <GLTF
            url="/models/GrandPiano.glb"
            onload={() => loaded = true}
            onerror={() => loadError = true}
        />

    </Canvas>
</div>
