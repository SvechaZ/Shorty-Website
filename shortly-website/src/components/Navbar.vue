<script setup>
    import {ref} from 'vue'

    const open = ref(false)
</script>

<template>
    <nav class="w-full bg-white">
        <div class="max-w-6xl mx-auto px-6 py-6 flex items-center justify-between">
            <!-- nav left -->
            <div class="flex items-center gap-10 ">
                <img src="../assets/logo-name.svg" alt="Shorty" class="h-8">

                <!-- Desktop Menu -->
                 <ul class="hidden md:flex gap-6 text-gray-400 font-semibold">
                    <li class="hover:text-black cursor-pointer">Features</li>
                    <li class="hover:text-black cursor-pointer">Pricing</li>
                    <li class="hover:text-black cursor-pointer">Resources</li>

                 </ul>
            </div>

            <!-- nva Right -->
             <div class="hidden md:flex items-center gap-6 font-semibold">
                <button class=" rounded-full border-2 border-blue-400 bg-transparent px-6 py-2 text-black hover:bg-blue-600 cursor-pointer hover:text-white ">Login</button>
                <button class="bg-cyan-500 text-white px-6 py-2 rounded-full hover:bg-cyan-400 cursor-pointer">Sign Up</button>
             </div>
             
             <!------------------- mobile menu ------------------------------------->
             <div  class="md:hidden absolute top-20 left-0 w-full bg-purple-900 text-white transition-all duration-300"
             :class="open ? 'block' : 'hidden'">
                      <ul class="text-center py-6 space-y-4 font-semibold">
                        <li class="cursor-pointer hover:text-cyan-400">Features</li>
                        <li class="cursor-pointer hover:text-cyan-400">Pricing</li>
                        <li class="cursor-pointer hover:text-cyan-400">Resources</li>
                    </ul>
                <!----------------------- login/sign up mobile --------------------------->
                    <div class="border-t border-white/30 py-4 text-center space-y-4">
                    <button class="block w-full">Login</button>
                    <button class="bg-cyan-500 w-4/5 mx-auto py-3 rounded-full hover:bg-cyan-400">Sign Up</button>
  </div>
             </div>
             
              <!------------------------ Hamburger (Mobile Only) ---------------------------->
            <button class="md:hidden text-3xl " @click="open = !open">
                <i class="fa-solid fa-bars text-2xl " :class="open ? 'hidden' : 'inline'" ></i>
                <i class="fa-solid fa-xmark text-2xl" :class="open ? 'inline' : 'hidden'"></i>
            </button>

            <!-- mobile size menu -->
             
        </div>
    </nav>

</template>

<style scoped>

</style>