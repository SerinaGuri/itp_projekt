
<!-- Sets the browser tab title. -->
<svelte:head>
    <title>Grand Piano Configurator</title>
</svelte:head>

<!-- Creates the main dark page. -->
<div class="min-h-screen bg-[#101010] text-white">

    <!-- Creates the navigation bar. -->
    <nav class="flex items-center justify-between border-b border-white/10 px-8 py-6">

        <!-- Displays the website logo. -->
        <h1 class="text-xl font-semibold tracking-widest">
            GRAND<span class="text-[#c5a46d]">.</span>
        </h1>

        <!-- Displays the navigation links. -->
        <div class="flex gap-8 text-sm text-gray-300">
            <a href="/" class="hover:text-[#c5a46d]">Home</a>
            <a href="#configurator" class="hover:text-[#c5a46d]">Configurator</a>
        </div>

    </nav>


<!-- Creates the homepage introduction section. -->
<section class="px-8 py-24 text-center">

    <!-- Displays a small introductory label. -->
    <p class="mb-5 text-sm tracking-[0.4em] text-[#c5a46d]">
        CRAFTED FOR PERFECTION
    </p>

    <!-- Displays the main homepage heading. -->
    <h2 class="mb-6 text-5xl font-light md:text-7xl">
        Your Piano. <span class="text-[#c5a46d]">Your Style.</span>
    </h2>

    <!-- Explains what visitors can do on the website. -->
    <p class="mx-auto max-w-xl text-gray-400">
        Design your own grand piano by choosing its colours, materials and features.
    </p>

</section>

<!-- Creates the area for the 3D piano preview. -->
<section id="configurator" class="mx-8 mb-12 flex min-h-[400px] items-center justify-center border border-white/10 bg-[#191919]">

    <!-- Displays a temporary message until the 3D model is loaded. -->
    <p class="text-sm tracking-widest text-gray-500">
        3D PIANO PREVIEW
    </p>

</section>

</div>
