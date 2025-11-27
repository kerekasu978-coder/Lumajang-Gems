<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Lumajang Explorer: Nature, Culture, and Adventure</title>
    <!-- Load Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Set Inter as the default font -->
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@100..900&display=swap');
        body {
            font-family: 'Inter', sans-serif;
            scroll-behavior: smooth;
        }
        .hero-bg {
            /* Using a strong placeholder to evoke the image of a volcano/nature */
            background-color: #0d9488; /* Teal/Nature color */
            background-image: linear-gradient(180deg, rgba(13, 148, 136, 0.7), rgba(6, 78, 59, 0.9)), 
                              url('https://placehold.co/1200x800/065F46/FFFFFF?text=Majestic+Lumajang+Landscape');
            background-size: cover;
            background-position: center;
        }
        .card-hover {
            transition: all 0.3s ease-in-out;
            border-bottom: 4px solid transparent;
        }
        .card-hover:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1), 0 4px 6px -2px rgba(0, 0, 0, 0.05);
            border-color: #3b82f6;
        }
    </style>
</head>
<body class="bg-gray-50 text-gray-800">

    <!-- Navigation Bar -->
    <nav class="sticky top-0 z-50 bg-white shadow-md">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex justify-between items-center h-16">
                <a href="#" class="flex-shrink-0 flex items-center">
                    <span class="text-2xl font-bold text-teal-600">Lumajang</span>
                    <span class="ml-1 text-xl font-light text-gray-700">Explorer</span>
                </a>
                <div class="hidden sm:ml-6 sm:flex sm:space-x-8">
                    <a href="#nature" class="text-gray-900 hover:text-teal-600 px-3 py-2 rounded-md text-sm font-medium transition">Nature</a>
                    <a href="#culture" class="text-gray-900 hover:text-teal-600 px-3 py-2 rounded-md text-sm font-medium transition">Culture</a>
                    <a href="#adventure" class="text-gray-900 hover:text-teal-600 px-3 py-2 rounded-md text-sm font-medium transition">Adventure</a>
                    <a href="#contact" class="text-gray-900 hover:text-teal-600 px-3 py-2 rounded-md text-sm font-medium transition">Plan Your Trip</a>
                </div>
            </div>
        </div>
    </nav>

    <!-- Hero Section -->
    <header class="hero-bg py-20 sm:py-32 md:py-40 text-white flex items-center justify-center">
        <div class="max-w-4xl mx-auto text-center px-4">
            <h1 class="text-5xl sm:text-6xl md:text-7xl font-extrabold tracking-tight mb-4 animate-pulse">
                Lumajang: Land of Thousand Peaks
            </h1>
            <p class="text-xl sm:text-2xl font-light mb-8 max-w-2xl mx-auto">
                Discover the mystical heart of East Java—where volcanoes meet waterfalls and ancient culture thrives.
            </p>
            <a href="#nature" class="inline-block bg-white text-teal-600 font-bold py-3 px-8 rounded-full shadow-lg hover:bg-gray-100 transition duration-300 transform hover:scale-105">
                Start Your Exploration
            </a>
        </div>
    </header>

    <main>
        <!-- Nature Section -->
        <section id="nature" class="py-16 sm:py-24 bg-white">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <h2 class="text-4xl font-extrabold text-center text-gray-900 mb-12">
                    <span class="text-teal-600">N</span>ature: The Untamed Majesty
                </h2>
                
                <div class="grid md:grid-cols-2 gap-10 items-center">
                    <div class="order-2 md:order-1">
                        <h3 class="text-3xl font-bold text-gray-900 mb-4">Mount Semeru & Bromo Tengger Semeru National Park</h3>
                        <p class="text-lg text-gray-600 mb-4">
                            Home to Mount Semeru, the highest peak in Java, this area is a spiritual pilgrimage for hikers and nature lovers. Conquer the summit and capture the powerful, raw beauty of an active volcanic landscape.
                        </p>
                        <ul class="list-disc list-inside text-gray-600 space-y-2 mb-6 ml-4">
                            <li>Trek the challenging trails to conquer the summit, Mahameru.</li>
                            <li>Witness breathtaking panoramic sunrises over the volcanic landscape.</li>
                            <li>Explore the vast, unique savannahs and caldera floor.</li>
                        </ul>
                        
                        <h3 class="text-3xl font-bold text-gray-900 mb-4">Tumpak Sewu Waterfall</h3>
                        <p class="text-lg text-gray-600 mb-4">
                            Often called the "Thousand Waterfalls," Tumpak Sewu is a phenomenal, multi-tiered cascade spilling over a vast curved cliff face. Experience the sheer power of nature and capture world-class, unique photos.
                        </p>
                        <ul class="list-disc list-inside text-gray-600 space-y-2 mb-6 ml-4">
                            <li>View the spectacular curtain of water from the panoramic viewpoint.</li>
                            <li>Descend into the valley for a close-up experience of the cascade's power.</li>
                            <li>A must-visit for travel photography due to its unique circular structure.</li>
                        </ul>
                        
                        <a href="#" class="text-teal-600 font-semibold hover:underline">View Nature Trails & Guides &rarr;</a>
                    </div>
                    
                    <div class="order-1 md:order-2">
                         <img src="https://placehold.co/600x400/065F46/FFFFFF?text=Mount+Semeru+Summit" 
                              alt="View of Mount Semeru Summit" 
                              class="rounded-xl shadow-2xl w-full object-cover aspect-video" 
                              onerror="this.onerror=null; this.src='https://placehold.co/600x400/065F46/FFFFFF?text=Mount+Semeru+Summit';"
                         >
                    </div>
                </div>
            </div>
        </section>

        <!-- Culture Section -->
        <section id="culture" class="py-16 sm:py-24 bg-gray-100">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <h2 class="text-4xl font-extrabold text-center text-gray-900 mb-12">
                    <span class="text-teal-600">C</span>ulture: The Soul of Java
                </h2>
                
                <div class="grid md:grid-cols-2 gap-10 items-center">
                    <div class="order-2 md:order-2">
                        <img src="https://placehold.co/600x400/991b1b/FFFFFF?text=Rengganis+Traditional+Dance" 
                             alt="Traditional Rengganis dance performance in Lumajang" 
                             class="rounded-xl shadow-2xl w-full object-cover aspect-video"
                             onerror="this.onerror=null; this.src='https://placehold.co/600x400/991b1b/FFFFFF?text=Rengganis+Traditional+Dance';"
                        >
                    </div>

                    <div class="order-1 md:order-1">
                        <h3 class="text-3xl font-bold text-gray-900 mb-4">Rengganis Dance & Local Traditions</h3>
                        <p class="text-lg text-gray-600 mb-4">
                            Lumajang's cultural heritage is rich with history, stemming from the ancient Singhasari Kingdom. Dive into the deep history of East Java by witnessing a powerful, authentic cultural performance.
                        </p>
                        <ul class="list-disc list-inside text-gray-600 space-y-2 mb-6 ml-4">
                            <li>Witness the Rengganis Dance, a vibrant performance embodying local folklore.</li>
                            <li>Explore traditional ceremonies and local art forms.</li>
                            <li>Connect personally with the soul and bravery of the local community.</li>
                        </ul>
                        
                        <h3 class="text-3xl font-bold text-gray-900 mb-4">The Culinary Delight: Pisang Agung</h3>
                        <p class="text-lg text-gray-600 mb-4">
                            Lumajang is renowned for its exclusive produce, particularly the Pisang Agung. This unique, giant local banana offers a distinct sweet-tart flavor unlike any other, guaranteeing a satisfying culinary moment.
                        </p>
                        <ul class="list-disc list-inside text-gray-600 space-y-2 mb-6 ml-4">
                            <li>Indulge in this exclusive, sweet delight, a genuine taste of Lumajang.</li>
                            <li>Taste traditional preparations, often served as fritters or chips.</li>
                            <li>A local specialty you simply can't find elsewhere in Indonesia.</li>
                        </ul>
                        
                        <a href="#" class="text-teal-600 font-semibold hover:underline">Explore Cultural Festivals &rarr;</a>
                    </div>
                </div>
            </div>
        </section>

        <!-- Adventure Section (Rewritten for better flow without FAB labels) -->
        <section id="adventure" class="py-16 sm:py-24 bg-white">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <h2 class="text-4xl font-extrabold text-center text-gray-900 mb-12">
                    <span class="text-teal-600">A</span>dventure: Thrills in the Green Heart
                </h2>
                
                <div class="grid md:grid-cols-3 gap-8">
                    <!-- Adventure Card 1: Cave Exploration -->
                    <div class="card-hover bg-white rounded-xl shadow-lg overflow-hidden">
                        <img src="https://placehold.co/400x250/22c55e/FFFFFF?text=Goa+Tetes+Cave+Entrance" 
                             alt="Person exploring a cave" 
                             class="h-48 w-full object-cover"
                             onerror="this.onerror=null; this.src='https://placehold.co/400x250/22c55e/FFFFFF?text=Goa+Tetes+Cave+Entrance';"
                        >
                        <div class="p-6">
                            <h4 class="text-xl font-bold text-gray-900 mb-2">Mysterious Caves</h4>
                            <p class="text-gray-600">Delve into the subterranean networks like Goa Tetes. This unique spelunking experience allows you to explore a hidden world of rock formations, offering a cool and challenging adventure for thrill-seekers.</p>
                        </div>
                    </div>

                    <!-- Adventure Card 2: River Rafting -->
                    <div class="card-hover bg-white rounded-xl shadow-lg overflow-hidden">
                        <img src="https://placehold.co/400x250/f97316/FFFFFF?text=Pekalen+River+Rafting" 
                             alt="Rafting on a fast river" 
                             class="h-48 w-full object-cover"
                             onerror="this.onerror=null; this.src='https://placehold.co/400x250/f97316/FFFFFF?text=Pekalen+River+Rafting';"
                        >
                        <div class="p-6">
                            <h4 class="text-xl font-bold text-gray-900 mb-2">Adrenaline Rafting</h4>
                            <p class="text-gray-600">Experience high-energy thrills on fast-flowing white-water rivers. Adrenaline rafting provides exhilarating rapids and stunning jungle views, perfect for a memorable team adventure with guides.</p>
                        </div>
                    </div>

                    <!-- Adventure Card 3: Off-Road Trekking -->
                    <div class="card-hover bg-white rounded-xl shadow-lg overflow-hidden">
                        <img src="https://placehold.co/400x250/5b21b6/FFFFFF?text=Volcanic+Sand+Dune+Trek" 
                             alt="Off-road vehicle trekking through muddy terrain" 
                             class="h-48 w-full object-cover"
                             onerror="this.onerror=null; this.src='https://placehold.co/400x250/5b21b6/FFFFFF?text=Volcanic+Sand+Dune+Trek';"
                        >
                        <div class="p-6">
                            <h4 class="text-xl font-bold text-gray-900 mb-2">Volcanic Treks</h4>
                            <p class="text-gray-600">Join a guided 4x4 tour across the rugged volcanic sand dunes. These treks offer access to remote and dramatic viewpoints of the Bromo-Semeru region, giving you a thrilling, unforgettable off-road journey.</p>
                        </div>
                    </div>
                </div>
            </div>
        </section>

    </main>

    <!-- Footer / Contact Section -->
    <footer id="contact" class="bg-gray-800 text-white py-12">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
            <h3 class="text-3xl font-bold mb-4">Plan Your Lumajang Journey</h3>
            <p class="text-gray-400 mb-8 max-w-xl mx-auto">
                Ready to experience the beauty of Lumajang? Contact us for personalized travel advice, itinerary planning, and booking services.
            </p>
            <a href="mailto:info@lumajangexplorer.com" class="inline-block bg-teal-600 text-white font-bold py-3 px-8 rounded-lg hover:bg-teal-700 transition duration-300 shadow-md">
                Get in Touch
            </a>
            
            <div class="mt-12 border-t border-gray-700 pt-8">
                <p class="text-sm text-gray-500">&copy; 2025 Lumajang Explorer. All rights reserved.</p>
                <p class="text-xs text-gray-500 mt-2">Designed for the Canvas Environment.</p>
            </div>
        </div>
    </footer>

</body>
</html>
