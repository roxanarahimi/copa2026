<template>
   <categories v-show="showCategories"/>
    <div class="top-nav-wrapper" style="z-index: 2000;" :class="{'position-fixed': route.name == 'home','position-absolute': route.name != 'home'}">
      <div class="top-nav">
        <div>
          <div class="d-flex h-100 justify-content-between align-self-center">


            <div class="d-flex justify-content-between">
              <nav class="inner-nav d-flex justify-content-between align-self-center p-0">
                <div class="nav-item d-grid">
                  <a href="/" id="top-home" class="nav-link align-self-center" :class="{'btn-red':route.name==='home'}">
                    <img src="/img/home.svg"  alt="">
                    <small class="d-block">خانه</small>
                  </a>
                </div>
                <div class="nav-item d-grid">
                  <a href="/about" id="top-about" class=" nav-link align-self-center"  :class="{'btn-red':route.name==='about'}">
                    <img src="/img/profile.svg" alt="">
                    <small class="d-block">درباره ما</small>
                  </a>
                </div>
                <div class="nav-item d-grid">
                  <div @click="categoriesToggle" id="top-products" class="nav-link align-self-center"  :class="{'btn-red':route.name==='category'}">
                    <img src="/img/box.svg" alt="">
                    <small class="d-block">محصولات</small>
                  </div>
                </div>

                <div class="nav-item d-grid">
                  <a href="/contact" id="top-contact" class="nav-link align-self-center"  :class="{'btn-red':route.name==='contact'}">
                    <img src="/img/call-calling.svg" alt="">
                    <small class="d-block">ارتباط با ما</small>
                  </a>
                </div>
                <div class="nav-item d-grid">
                  <a href="/blog" id="top-blog" class="nav-link align-self-center"  :class="{'btn-red':route.name==='blog'}">
                    <img src="/img/note-2.svg" alt="">
                    <small class="d-block">بلاگ</small>
                  </a>
                </div>
              </nav>
            </div>

            <div class="d-grid h-100">
                <img src="/img/logo.png" class="align-self-center d-inline-block img-fluid d-none d-md-block" width="60px"  alt="">
                <img src="/img/logo.png" class="align-self-center d-inline-block img-fluid d-md-none" width="50px"  alt="">
            </div>
          </div>

        </div>
      </div>
      <!--    <div @click="scrollNav('left')" class="d-grid d-lg-none cursor">-->
      <!--      <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" fill="black" class="bi bi-caret-right-fill align-self-center text-dark mx-2" viewBox="0 0 16 16">-->
      <!--        <path d="m3.86 8.753 5.482 4.796c.646.566 1.658.106 1.658-.753V3.204a1 1 0 0 0-1.659-.753l-5.48 4.796a1 1 0 0 0 0 1.506z"/>-->
      <!--      </svg>-->
      <!--    </div>-->
    </div>
</template>
<script>
import {useRoute} from "vue-router";
import Categories from "@/components/Categories.vue";
import {onMounted, ref} from "vue";

export default {
  components: {Categories},
  setup() {
    const route = useRoute()
    const navToggle = (id, n) => {
      document.querySelector('#section--' + n)?.scrollIntoView();
      // console.log (document.querySelector('#section--'+n).scrollIntoView());
      // document.querySelector('#section--'+n).scrollIntoView();

      // setTimeout(() => {
      //   document.querySelectorAll('.btn-red')?.forEach((element) => {
      //     element.classList.remove('btn-red');
      //   });
      //   document.querySelector('#top-' + id)?.classList.add('btn-red');
      // }, 100)
      // document.querySelector('.btn-red2')?.classList.add('btn-gray');
      // document.querySelector('.btn-red2')?.classList.remove('btn-red2');
      // document.querySelector('#side-'+id)?.classList.add('btn-red2');

    }
    const showCategories = ref(false)
    const categoriesToggle = ()=>{
      showCategories.value = !showCategories.value;
    }
    const scrollNav = (dir)=>{
      let offset = 0;

      if (dir === 'left') {
        offset += 150;
      } else {
        offset -= 10;
      }

      document.querySelector('.inner-nav').style.transform =
          `translateX(${offset}px)`;
    }
    onMounted(()=>{
      document.querySelectorAll('.category').forEach((cat)=>{
        cat.addEventListener('click', ()=>{
          showCategories.value = false;
        })
      })
    })
    return {
      navToggle,scrollNav,route, showCategories, categoriesToggle
    }
  }
}
</script>

<style scoped>

</style>