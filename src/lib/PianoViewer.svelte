
<script>
    import * as THREE from 'three';
    // Importiert die 3D-Leinwand und die Threlte-Komponenten.
    import { Canvas, T } from '@threlte/core';

    // Importiert das GLB-Modell und die Kamerasteuerung.
    import { GLTF, OrbitControls } from '@threlte/extras';

    // Empfängt die ausgewählte Farbe von der Hauptseite.
    let { selectedColor = 'Original' } = $props();

    // Speichert den Ladezustand des Klaviermodells.
    let loaded = $state(false);

    // Speichert mögliche Ladefehler.
    let loadError = $state(false);

    // Speichert die geladene 3D-Szene.
    let pianoScene = $state.raw(null);

    // Speichert die ursprünglichen Farben.
    let originalColors = new Map();

    // Definiert die verfügbaren Farben.
    const colors = {
        Original: null,
        Black: '#181818',
        White: '#e8e4dc',
        Brown: '#51301f'
    };

    // Reagiert auf Änderungen der Farbe oder der geladenen Szene.
    
    // Reagiert sofort auf Änderungen der ausgewählten Farbe.
    $effect(() => {
        // Liest die aktuelle Farbe aus der Hauptseite.
        const currentColor = selectedColor;

        // Wartet, bis das Klaviermodell geladen wurde.
        if (!pianoScene) return;

        // Durchläuft alle Objekte der 3D-Szene.
        pianoScene.traverse((object) => {

            // Überspringt Objekte ohne Geometrie oder Farbe.
            if (!object.isMesh || !object.material?.color) return;

            // Speichert die ursprüngliche Farbe einmalig.
            if (!originalColors.has(object.uuid)) {
                originalColors.set(object.uuid, object.material.color.clone());
            }

            // Stellt die ursprüngliche Farbe wieder her.
            if (currentColor === 'Original') {
                object.material.color.copy(originalColors.get(object.uuid));
                // Markiert das Material als verändert.
            }

            // Wendet die ausgewählte transparente Farbtönung an.
            else if (colors[currentColor]) {
            object.material.color.copy(originalColors.get(object.uuid)).lerp(new THREE.Color(colors[currentColor]), 0.6);
            
        }
                    });
    });

</script>

<!-- Erstellt den äußeren Bereich der 3D-Vorschau. -->
<div class="relative h-[500px] w-full overflow-hidden rounded-xl bg-[#181818]">

    <!-- Zeigt den Ladehinweis während des Ladevorgangs. -->
    {#if !loaded && !loadError}
        <div class="absolute inset-0 z-10 flex items-center justify-center text-[#c5a46d]">
            Loading piano model...
        </div>
    {/if}

    <!-- Zeigt eine Fehlermeldung bei einem Ladefehler. -->
    {#if loadError}
        <div class="absolute inset-0 z-10 flex items-center justify-center text-red-400">
            Could not load piano model.
        </div>
    {/if}

    <!-- Erstellt die 3D-Szene. -->
    <Canvas renderMode="always">

        <!-- Erstellt die Perspektivkamera. -->
        <T.PerspectiveCamera
            makeDefault
            position={[8, 5, 8]}
            fov={45}
        >
            <!-- Ermöglicht das Drehen und Zoomen der Kamera. -->
            <OrbitControls
                enableDamping
                enableZoom
                enableRotate
                enablePan={false}
                minDistance={3}
                maxDistance={20}
            />
        </T.PerspectiveCamera>

        <!-- Fügt eine gleichmäßige Grundbeleuchtung hinzu. -->
        <T.AmbientLight intensity={1.5} />

        <!-- Fügt eine gerichtete Lichtquelle hinzu. -->
        <T.DirectionalLight position={[5, 8, 5]} intensity={2} />

        <!-- Lädt das Klaviermodell und verbindet die 3D-Szene. -->
        <GLTF
            url="/models/GrandPiano.glb"
            bind:scene={pianoScene}
            onload={() => loaded = true}
            onerror={() => loadError = true}
        />

    </Canvas>
</div>
