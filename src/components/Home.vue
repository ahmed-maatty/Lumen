<script setup>
    import homeImg from "../assets/hero-dashboard.svg";
</script>

<template>
    <section id="Home flex flex-column gap-4">
        <div class="main-content flex justify-between items-center w-full">
            <div class="home-content flex flex-col justify-start gap-8 txt-main-color w-2/5">
                <h3 class="flex items-center gap-3 rounded-full py-2 px-4">
                    <span class="w-3 h-3 rounded-full bg-red-500"></span>
                    <p class="">Full-service marketing studio</p>
                </h3>
                <h1 class="">
                    Marketing that turns attention into growth.
                </h1>
                <p class="txt-sub-color">
                    Lumen pairs sharp strategy with bold creative and measurable performance, so your brand gets noticed, remembered and chosen.
                </p>
                <div class="home-btns flex items-center gap-8">
                    <button class="orange-btn py-3 px-5  rounded-full">Book a strategy call</button>
                    <button class="btn py-3 px-5 rounded-full">See our work</button>
                </div>
            </div>
            <div class="home-img w-3/6 ">
                <img :src="homeImg" alt="hero_img">
            </div>
        </div>
        <div></div>
    </section>
</template>

<style scoped>
    .home-content h3{
        background-color:#ffe3d9;
        width:fit-content;
        
    }
    .home-content h3 p {
        font-size:18px;
        font-weight:400;
    }
    .home-content h1 {
        font-size:70px;
        font-weight:600;
    }
    .home-content p {
        font-size:20px;
        font-weight:400;
    }
    .home-content .home-btns .orange-btn {
        background-color:#ff5b2e;
        font-weight:500;
        font-size:18px;
    }

    .home-content .home-btns .btn {
        border:1px solid #101114;
    }

    .home-img img {
        object-fit: contain;
        width:100%;
        height:800px;
    }
</style>