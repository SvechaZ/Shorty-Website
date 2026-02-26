<script setup>

</script>

<template>
    <footer  class="w-full bg-gray-900 text-white py-16">
        <div class="max-w-6xl mx-auto px-6 flex flex-col items-center text-center gap-10 md:flex-row md:items-start md:text-left">
            <!-- logo -->
            <img src="../assets/logo-name-white.svg" alt="logo" class="h-8">

            <!-- FAQ -->

            <div class="flex flex-col gap-8 md:flex-row md:flex-1 md:justify-center">
                <!-- Features -->
                <div>
                    <h4 class="font-bold mb-4">Features</h4>
                    <ul class="space-y-2 text-gray-400">
                        <li class="hover:text-cyan-400 cursor-pointer">Link Shortening</li>
                        <li class="hover:text-cyan-400 cursor-pointer">Branded Links</li>
                        <li class="hover:text-cyan-400 cursor-pointer">Analytics</li>
                    </ul>
                </div>
                <!-- Resources -->
                 <div>
                     <h4 class="font-bold mb-4">Resources</h4>
                       <ul class="space-y-2 text-gray-400">
                           <li class="hover:text-cyan-400 cursor-pointer">Blog</li>
                           <li class="hover:text-cyan-400 cursor-pointer">Developers</li>
                           <li class="hover:text-cyan-400 cursor-pointer">Support</li>
                       </ul>
                 </div>
                 <!-- Comapny -->
                 <div>
                     <h4 class="font-bold mb-4">Company</h4>
                    <ul class="space-y-2 text-gray-400">
                        <li class="hover:text-cyan-400 cursor-pointer">About</li>
                        <li class="hover:text-cyan-400 cursor-pointer">Our Team</li>
                        <li class="hover:text-cyan-400 cursor-pointer">Contact</li>
                    </ul>
                 </div>

            </div>
            <!-- social icon -->
             <div class="flex gap-6">
                <i class="fa-brands fa-facebook cursor-pointer transition hover:text-cyan-400"></i>
                <i class="fa-brands fa-twitter cursor-pointer transition hover:text-cyan-400"></i>
                <i class="fa-brands fa-pinterest cursor-pointer transition hover:text-cyan-400"></i>
                <i class="fa-brands fa-instagram cursor-pointer transition hover:text-cyan-400"></i>
             </div>
        </div>
    </footer>

</template>


<style scoped > 

</style>