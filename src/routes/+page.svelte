
<script>
    let selectedColor = $state('Black'); // Sets black as the default colour.
</script>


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


<!-- Creates a grid for the preview and customization panel. -->
<section id="configurator" class="mx-8 mb-12 grid gap-6 lg:grid-cols-3">

    <!-- Creates the piano preview area. -->
    <div class="flex min-h-[400px] items-center justify-center border border-white/10 bg-[#191919] lg:col-span-2">

        <!-- Displays a temporary preview message. -->
        <p class="text-sm tracking-widest text-gray-500">
            3D PIANO PREVIEW
        </p>

    </div>

    <!-- Creates the customization panel. -->
    <div class="border border-white/10 bg-[#191919] p-6">

        <!-- Displays the panel heading. -->
        <h3 class="mb-4 text-xl font-light">
            Customize Piano
        </h3>

        <!-- Describes the panel. -->
        <p class="text-sm text-gray-400">
            Choose your preferred piano design.
        </p>
        
<!-- Stores the currently selected piano colour. -->
<script>
    let selectedColor = $state('Black'); // Sets black as the default colour.
</script>

<!-- Creates the colour selection section. -->
<div class="mt-8">

    <!-- Displays the section heading. -->
    <h4 class="mb-4 text-sm tracking-widest text-[#c5a46d]">COLOUR</h4>

    <!-- Displays the available colour buttons. -->
    <div class="flex gap-4">

       <!-- Selects black as the piano colour. -->
<button aria-label="Black" onclick={() => selectedColor = 'Black'} class="h-9 w-9 rounded-full border-2 border-[#c5a46d] bg-black"></button>

<!-- Selects white as the piano colour. -->
<button aria-label="White" onclick={() => selectedColor = 'White'} class="h-9 w-9 rounded-full border border-gray-400 bg-white"></button>

<!-- Selects brown as the piano colour. -->
<button aria-label="Brown" onclick={() => selectedColor = 'Brown'} class="h-9 w-9 rounded-full border border-gray-400 bg-[#654321]"></button>
    </div>

    <!-- Displays the currently selected colour. -->
    <p class="mt-4 text-sm text-gray-400">Selected: {selectedColor}</p>

</div>

    </div>

</section>


</div>
