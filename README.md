<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Your Name | Personal Portfolio</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;700;800&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Inter', sans-serif;
        }
        .gradient-text {
            background: linear-gradient(to right, #3b82f6, #8b5cf6);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }
        .card-hover-effect {
            transition: transform 0.3s ease-in-out, box-shadow 0.3s ease-in-out;
        }
        .card-hover-effect:hover {
            transform: translateY(-8px);
            box-shadow: 0 20px 25px -5px rgb(0 0 0 / 0.1), 0 8px 10px -6px rgb(0 0 0 / 0.1);
        }
    </style>
</head>
<body class="bg-gray-900 text-gray-200">

    <!-- Header & Navigation -->
    <header class="bg-gray-900/80 backdrop-blur-sm fixed top-0 left-0 right-0 z-50">
        <div class="container mx-auto px-6 py-4 flex justify-between items-center">
            <a href="#" class="text-2xl font-bold gradient-text">Fidget Finds</a>
            <nav class="hidden md:flex space-x-8">
                <a href="#about" class="hover:text-blue-400 transition-colors duration-300">About</a>
                <a href="#projects" class="hover:text-blue-400 transition-colors duration-300">fidget</a>
                <a href="#contact" class="hover:text-blue-400 transition-colors duration-300">Sales</a>
            </nav>
            <button id="mobile-menu-button" class="md:hidden text-gray-300 focus:outline-none">
                <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16m-7 6h7"></path></svg>
            </button>
        </div>
        <!-- Mobile Menu -->
        <div id="mobile-menu" class="hidden md:hidden px-6 pb-4">
            <a href="#about" class="block py-2 text-center hover:bg-gray-800 rounded">About</a>
            <a href="#projects" class="block py-2 text-center hover:bg-gray-800 rounded">Projects</a>
            <a href="#contact" class="block py-2 text-center hover:bg-gray-800 rounded">Contact</a>
        </div>
    </header>

    <main class="pt-24">
        <!-- Hero Section -->
        <section id="hero" class="container mx-auto px-6 py-24 text-center">
            <h1 class="text-5xl md:text-7xl font-extrabold mb-4">
                Hi, were <span class="gradient-text">Fidget Finds</span>.
            </h1>
            <p class="text-xl md:text-2xl text-gray-400 max-w-3xl mx-auto">
                Were a passionate business creating fidgets to enjoy lifes biggest and smallest moments.
            </p>
            <div class="mt-8">
                <a href="#projects" class="bg-blue-600 hover:bg-blue-700 text-white font-bold py-3 px-8 rounded-full transition-transform duration-300 inline-block transform hover:scale-105">
                    View our fidgets
                </a>
            </div>
        </section>

        <!-- About Section -->
        <section id="about" class="bg-gray-800/50 py-20">
            <div class="container mx-auto px-6">
                <h2 class="text-4xl font-bold text-center mb-12">About us</h2>
                <div class="flex flex-col md:flex-row items-center gap-12">
                    <div class="md:w-1/3 text-center">
                        <img src="https://placehold.co/400x400/1f2937/9ca3af?text=Your\nPhoto" alt="A portrait of Your Name" class="rounded-full w-64 h-64 mx-auto border-4 border-gray-700 shadow-lg">
                    </div>
                    <div class="md:w-2/3">
                        <p class="text-gray-300 leading-relaxed mb-4">
                            Hello! Were a duo which go to school in Brisbane. We love printing and making high quality fidgets. We have a wide range of fidgets for you to choose from. Thanks for coming!
                        </p>
                        <p class="text-gray-300 leading-relaxed">
                            Over the last few months we have perfected and revolutionised our fidgets to perfectly fit your preferences!
                        </p>
                    </div>
                </div>
            </div>
        </section>

        <!-- Projects Section -->
        <section id="projects" class="py-20">
            <div class="container mx-auto px-6">
                <h2 class="text-4xl font-bold text-center mb-12">Our fidgets</h2>
                <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
                    
                    <!-- Project Card 1 -->
                    <div class="bg-gray-800 rounded-lg overflow-hidden card-hover-effect">
                        <img src="https://placehold.co/600x400/1f2937/9ca3af?text=Project+One" alt="Screenshot of Project One" class="w-full h-48 object-cover">
                        <div class="p-6">
                            <h3 class="text-2xl font-bold mb-2">Project One</h3>
                            <p class="text-gray-400 mb-4">A brief description of the project, the technologies used, and the problem it solves.</p>
                            <a href="#" class="text-blue-400 hover:text-blue-500 font-semibold">View Project &rarr;</a>
                        </div>
                    </div>

                    <!-- Project Card 2 -->
                    <div class="bg-gray-800 rounded-lg overflow-hidden card-hover-effect">
                        <img src="https://placehold.co/600x400/1f2937/9ca3af?text=Project+Two" alt="Screenshot of Project Two" class="w-full h-48 object-cover">
                        <div class="p-6">
                            <h3 class="text-2xl font-bold mb-2">Project Two</h3>
                            <p class="text-gray-400 mb-4">A brief description of the project, the technologies used, and the problem it solves.</p>
                            <a href="#" class="text-blue-400 hover:text-blue-500 font-semibold">View Project &rarr;</a>
                        </div>
                    </div>

                    <!-- Project Card 3 -->
                    <div class="bg-gray-800 rounded-lg overflow-hidden card-hover-effect">
                        <img src="https://placehold.co/600x400/1f2937/9ca3af?text=Project+Three" alt="Screenshot of Project Three" class="w-full h-48 object-cover">
                        <div class="p-6">
                            <h3 class="text-2xl font-bold mb-2">Project Three</h3>
                            <p class="text-gray-400 mb-4">A brief description of the project, the technologies used, and the problem it solves.</p>
                            <a href="#" class="text-blue-400 hover:text-blue-500 font-semibold">View Project &rarr;</a>
                        </div>
                    </div>

                </div>
            </div>
        </section>

        <!-- Contact Section -->
        <section id="contact" class="bg-gray-800/50 py-20">
            <div class="container mx-auto px-6 text-center">
                <h2 class="text-4xl font-bold mb-4">Get In Touch</h2>
                <p class="text-gray-400 max-w-2xl mx-auto mb-8">
                    I'm currently open to new opportunities and collaborations. If you have a project in mind or just want to say hello, feel free to reach out!
                </p>
                <a href="mailto:your.email@example.com" class="bg-purple-600 hover:bg-purple-700 text-white font-bold py-3 px-8 rounded-full transition-transform duration-300 inline-block transform hover:scale-105">
                    Say Hello
                </a>
            </div>
        </section>
    </main>

    <!-- Footer -->
    <footer class="bg-gray-900 py-8">
        <div class="container mx-auto px-6 text-center text-gray-500">
            <p>&copy; 2024 Your Name. All Rights Reserved.</p>
        </div>
    </footer>

    <script>
        // JavaScript for the mobile menu toggle
        const mobileMenuButton = document.getElementById('mobile-menu-button');
        const mobileMenu = document.getElementById('mobile-menu');

        mobileMenuButton.addEventListener('click', () => {
            mobileMenu.classList.toggle('hidden');
        });

        // Close mobile menu when a link is clicked
        const mobileMenuLinks = mobileMenu.getElementsByTagName('a');
        for (let link of mobileMenuLinks) {
            link.addEventListener('click', () => {
                mobileMenu.classList.add('hidden');
            });
        }
    </script>

</body>
</html>
