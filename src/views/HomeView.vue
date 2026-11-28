<template>

  <div class="wrapper position-relative " :style="{ backgroundColor: bgColor }">

    <section id="section--1" class="section"></section>
    <section id="section--2" class="section"></section>
    <section id="section--3" class="section"></section>
    <section id="section--4" class="section"></section>
    <section id="section--5" class="section"></section>

    <div class="position-fixed mx-auto vh-100 overflow-hidden fixed-part-hero" style="">
      <div class="position-absolute w-100" style="top: 0; right: 0;">
        <img src="/img/7.png" style="position:absolute; top:70px; right: 60px; width: 150px" alt="">
        <img src="/img/5.png" style="position:absolute; top:150px; right: 0; width: 120px" alt="">
        <img src="/img/4.png" style="position:absolute; top:180px; right: 180px; width: 100px" alt="">

        <img src="/img/sun.png" style="position:absolute; width: 80px" :style="{top:sunTop, right:sunRight}">

        <img src="/img/9.png" style="position:absolute; top:60px; left: 60px; width: 150px" alt="">
        <img src="/img/6.png" style="position:absolute; top:150px; left: 0; width: 120px" alt="">
        <img src="/img/8.png" style="position:absolute; top:180px; left: 190px; width: 100px" alt="">
      </div>

      <!--        <div class="hero d-grid vh-100 overflow-hidden mx-auto" style="position: fixed; bottom:0; width: 100%">-->
      <div class="align-self-end mx-auto vh-100 d-grid h-100 overflow-hidden position-relative">
        <div class=" justify-content-end position-absolute bottom-0 d-none d-lg-block">
          <img src="/img/copa.png" class="banner-width position-relative" >
          <img :src="`/img/car2/${String(currentFrame).padStart(4, '0')}.webp`" class="w-100 position-absolute car d-none d-md-block" :style="{ transform:scale,top:carTop,right:carRight }" style="z-index: 20;"  >
        </div>
        <div class=" justify-content-end position-absolute bottom-0 h-auto d-lg-none" >
          <img src="/img/copaM.png" class="banner-width  position-relative"  >
          <img :src="`/img/car2/${String(currentFrame).padStart(4, '0')}.webp`" class="w-100 position-absolute car d-md-none" :style="{ transform:scaleM,top:carTopM,right:carRightM }" style="z-index: 20;"  >
        </div>
      </div>
      <!--        </div>-->

<!--      <div class=" position-fixed mx-auto fixed-part-hero">-->
<!--        <nav-bar/>-->
<!--      </div>-->
    </div>

  </div>
<!--  <div class="position-fixed w-100 " style="top: 0; left: 0;height: 100vh">-->
<!--    <img :src="`/img/car2/${String(currentFrame).padStart(4, '0')}.webp`" class="w-100 position-absolute car d-md-none" :style="{ transform: scaleM,top:carTopM,right:carRightM }" style="z-index: 20;"  >-->
<!--  </div>-->
  <div v-if="content" class="content text-center mx-auto w-100 homeTxt" style="z-index: 2000">
    <div class="mx-auto text-justify" style="color:black;max-width: 500px;">
      <h2 class="mx-auto homeTitle text-center">{{ content.titleBlack }}<span class="color-red">{{
          content.titleRed
        }}</span></h2>
      <h5 class="mx-auto text-center">{{ content.txt }}</h5>

    </div>
    <router-link v-if="content.link" :to="content.link" class="mx-auto h6 btn-redd d-inline-block">
      <!--            <img src="/img/profile.svg" alt="">-->
      {{ content.label }}
    </router-link>

  </div>
  <loader v-if="isLoading"/>

</template>

<script setup>
import {ref, onMounted, onUnmounted, computed, onBeforeMount} from "vue";
import Loader from "@/components/Loader.vue";
const isLoading = ref(true)
const scrollY = ref(0);

const handleScroll = () => {
  scrollY.value = window.scrollY;
};
const contents = [
  {
    titleBlack: 'داستان ما از اینجا ',
    titleRed: 'شروع شد !',
    txt: 'که تصمیم گرفتیم دنیارو خوشمزه تر و شیرین تر کنیم',
    // link: '/about',
    // label: 'درباره ما'
  },
  {
    titleBlack: 'این ',
    titleRed: 'خوشمزگی و شیرینی',
    txt: 'باید به دست شما میرسید پس کلی محصول هیجان انگیز تولید کردیم',
    // link: '/products',
    // label: 'محصولات'
  },
  // {
  //   titleBlack: 'راه هــــای ',
  //   titleRed: 'ارتبــــاطی',
  //   txt: '',
  //   // link: '/contact',
  //   // label: 'تماس با ما'
  // },
  {
    titleBlack: 'دنیای ',
    titleRed: 'کــــوپا',
    txt: 'دنیای کوپا زمانی شکل گرفت که محدودیت ها برای لذت بردن از این طعم ها برداشته شد، زمانی که هرکس با خلاقیتش ترکیب جدیدی ساخت',
    // link: '/blog',
    // label: 'بلاگ'
  },

];
const content = ref(contents[0])
const sunTop = ref('30vh');
const sunRight = ref('5%');
const height = window.innerHeight;
const scale = ref('scale(0.95)');
const carTop = ref('-35%');
const carRight = ref('-5%');

const scaleM = ref('scale(1)');
const carTopM = ref('-11%');
const carRightM = ref('-5%');

const bgColor = computed(() => {
  if (scrollY.value < height) {
    // sunTop.value = '30vh';
    // sunRight.value = '5%';

    // scaleM.value = 'scale(1.1)';
    // carTopM.value = '-15.5%';
    // carRightM.value = '-5%';

    content.value = {};
    // document.querySelector('.btn-red')?.classList.remove('btn-red');
    // document.querySelector('#top-home')?.classList.add('btn-red');
    return "#FFE9CF";
  }

  if (scrollY.value < 2 * height) {
    sunTop.value = '20vh';
    sunRight.value = '25%';
    // document.querySelector('.btn-red')?.classList.remove('btn-red');
    // document.querySelector('#top-about')?.classList.add('btn-red');
    content.value = contents[0];

    // width.value = 'scale(1.2)'
    // scale.value = 'scale(0.9)'
    // carTop.value = '-38%'
    // carRight.value = '-4%'
    // scaleM.value = 'scale(1.1)';
    // carTopM.value = '-16%';
    // carRightM.value = '-10%';
    return "#CFE8FF";
  }
  if (scrollY.value < 3 * height) {
    sunTop.value = '10vh';
    sunRight.value = '50%';
    // document.querySelector('.btn-red')?.classList.remove('btn-red');
    // document.querySelector('#top-products')?.classList.add('btn-red');
    content.value = contents[1];

    // width.value = 'scale(1.1)'
    // scale.value = 'scale(0.9)'
    // carTop.value = '-38%'
    // carRight.value = '-4%'
    //
    // scaleM.value = 'scale(1.3)';
    // carTopM.value = '-16%';
    // carRightM.value = '-12%';
    return "#00a7d5";
  }
  if (scrollY.value < 4 * height) {
    sunTop.value = '25vh';
    sunRight.value = '70%';
    // document.querySelector('.btn-red')?.classList.remove('btn-red');
    // document.querySelector('#top-contact')?.classList.add('btn-red');
    content.value = contents[2];
    // width.value = 'scale(1.05)'
    // scale.value = 'scale(0.8)'
    // carTop.value = '-37%'
    // carRight.value = '-3%'
    // scaleM.value = 'scale(1.3)';
    // carTopM.value = '-12%';
    // carRightM.value = '-20%';
    return "#FFBC92";
  }

  sunTop.value = '50vh';
  sunRight.value = '100%';
  // document.querySelector('.btn-red')?.classList.remove('btn-red');
  // document.querySelector('#top-blog')?.classList.add('btn-red');

  content.value = contents[3];

  // width.value = 'scale(1)'
  // scale.value = 'scale(0.8)'
  // carTop.value = '-36%'
  // carRight.value = '-3%'
  // scaleM.value = 'scale(1.3)';
  // carTopM.value = '-12%';
  // carRightM.value = '-20%';
  return "#104970";


});


const totalFrames = 180
const currentFrame = ref(1)
const handleScroll3 = () => {
  const maxScroll =
      document.documentElement.scrollHeight - window.innerHeight

  const progress = window.scrollY / maxScroll

  const frame = Math.min(
      totalFrames,
      Math.floor(progress * (totalFrames - 1)) + 1
  )

  currentFrame.value = frame
  // if (frame !== currentFrame.value) {
  //   currentFrame.value = frame
  // }
}

onBeforeMount(async () => {
  // const img0 = new Image();
  // img0.src='/img/loader.svg'
  const img1 = new Image();
  img1.src='/img/copaM.png'
  const promises = []

  for (let i = 1; i <= 180; i++) {
    promises.push(
        new Promise(resolve => {
          const img = new Image()
          img.onload = resolve
          img.onerror = resolve
          img.src = `/img/car2/${String(i).padStart(4, '0')}.webp`
        })
    )
  }
  await Promise.all(promises).then(()=>{
    isLoading.value=false;
  })

})
onMounted(() => {


  window.addEventListener("scroll", handleScroll);
  // for (let i = 1; i <= 180; i++) {
  //   const img = new Image()
  //   img.src = `/img/car/Comp_${String(i).padStart(5, '0')}.png`
  // }

  window.addEventListener('scroll', handleScroll3)
});

onUnmounted(() => {
  window.removeEventListener("scroll", handleScroll);
  // window.removeEventListener('scroll', handleScroll2)

});
</script>

<style scoped>


::-webkit-scrollbar {
  width: 0 !important;
}
</style>