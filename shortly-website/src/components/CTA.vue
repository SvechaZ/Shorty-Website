<script setup>
    import bgDesktop from '../assets/bg-Desktop.svg'

</script>

<template>
    <section  class="w-full bg-purple-900 py-24 flex items-center justify-center text-center"
  :style="{ backgroundImage: `url(${bgDesktop})`, backgroundRepeat: 'no-repeat', backgroundSize: 'cover'}">
        <div>
            <h2 class="text-3xl md:text-4xl font-bold text-white" >Boost your links today.</h2>
            <button  class="mt-6 bg-cyan-500 text-white px-8 py-3 rounded-full hover:bg-cyan-400 cursor-pointer ">Get Started</button>
        </div>

    </section>

</template>


<style scoped > 

</style>