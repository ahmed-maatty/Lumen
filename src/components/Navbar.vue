<script setup>
    import logo from "../assets/logo-mark.svg"
</script>

<template>
    <nav class="main-bg-color flex justify-between items-center px-8 py-4 h-20">
        <div class="logo flex items-center gap-4" >
            <img :src="logo" alt="logo" class="h-10 w-10 object-contain ">
            <h1 class="txt-main-color">Lumen</h1>
            
        </div>
        <div class="links flex items-center justify-center gap-12 txt-main-color" >
            <a href="#">Services</a>
            <a href="#">Work</a>
            <a href="#">Process</a>
            <a href="#">Contact</a>
        </div>
        <div class="btn">
            <button class="bg-black py-3 px-4 text-center rounded-full text-white" >Get a free audit</button>
        </div>
    </nav>
</template>

<style scoped>
    .links a {
        font-size :18px;
        font-weight:500;
    }

    .logo h1 {
        font-size : 22px;
        font-weight:600;
    }
</style>