<script setup>
    import logo from "../assets/logo-mark.svg"
</script>
<template>
    <footer class="flex justify-between items-center p-8">
        <div class="logo flex items-center gap-4">
            <img :src="logo" alt="logo" class="h-14 w-14 object-contain">
            <h1>Lumen</h1>
        </div>
        <div class="flex items-center gap-8 links">
            <a href="#">Services</a>
            <a href="#">Work</a>
            <a href="#">Process</a>
            <a href="#">Contact</a>
        </div>
        <div>
            <p class="txt-sub-color">© 2026 Lumen Studio. Concept design.</p>
        </div>
    </footer>
</template>


<style scoped>
    footer {
        border-top:1px solid grey;
    }
    .logo h1 {
        font-size:22px;
        font-weight:600;
    }
    .links a{
        font-size:18px;
        font-weight:500;
    }
</style>