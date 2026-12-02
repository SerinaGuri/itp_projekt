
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

</div>
