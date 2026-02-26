<script setup>

</script>

<template>
    <section class="w-full bg-gray-100 py-24">
        <!------------------------------------- shorten box --------------------------------------->
        <div  class="max-w-6xl mx-auto px-6">

              <div class="bg-purple-900 p-6 rounded-xl -mt-20 flex flex-col gap-4 md:flex-row md:items-center">
                <!----------------------------------- search---------------------------------->
                <input type="text" placeholder="Shorten a link here..." class="w-full px-4 py-3 rounded-md outline-none
                 bg-white border border-transparent focus:border-amber-600 focus:ring-2 focus:ring-amber-800">
                <!-- button search -->
                <button class="bg-yellow-500 text-white px-6 py-3 rounded-md hover:bg-amber-500 whitespace-nowrap cursor-pointer ">Shorten It!</button>
            </div>
            <!------------------------------------result------------------------------------------ -->
             <div class="mt-8 space-y-4">
                <div
    class="bg-white p-4 rounded-md flex flex-col gap-4 md:flex-row md:items-center md:justify-between">
    <p class="truncate font-bold"><a href="#" class="hover:text-blue-500">https://www.frontendmentor.io</a></p>

    <div class="flex flex-col gap-3 md:flex-row md:items-center">
      <span class="text-cyan-500">
        <a href="#">https://short.ly/abc123</a>
      </span>

      <button class="bg-cyan-500 text-white px-6 py-2 rounded-md hover:bg-cyan-900 cursor-pointer">
        Copy
      </button>
    </div>
  </div>

             </div>
        </div>
      

    </section>

</template>


<style scoped > 

</style>