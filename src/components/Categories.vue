<template>
<div class="w-100 h-100-100 position-absolute top-50-right-0" id="cats">
  <div class="row rounded rounded-5 border border-light mx-auto p-md-5" style="background: rgba(255,255,255,0.90); width: 70%;">
    <div v-for="cat in categories" class="col-6 col-md-4 col-lg-3 mb-3">
      <a :href="'/category/'+cat.slug"  class="category row rounded rounded-4 border border-light mx-auto p-md-3" style="background: rgba(255,255,255,0.80); width: 100%; height: 100%">
        <img :src="cat.image" class="w-100" alt="">
        <p class="text-center" style="font-family: IranYekanExtraBlack !important">{{cat.title}}</p>
      </a>
    </div>
  </div>
</div>
</template>
<script>
import NavBar from '@/components/NavBar.vue'
export default {
  components: {NavBar},
  setup(){
    const categories = [
      {id:1,title:'اوکوپا',slug:'ocopa', image:'/img/products/ocopa.png',class:'bg-gradient-blue'},
      {id:2,title:'شکلات صبحانه',slug:'chocolate', image:'/img/products/chocolate.png',class:'bg-gradient-brown'},
      {id:3,title:'بیسکوئیت',slug:'wheat', image:'/img/products/wheat.png', class:'bg-gradient-yellow'},
      {id:4,title:'ویفر',slug:'wafer',  image:'/img/products/vifer.png',class:'bg-gradient-red'},
      {id:5,title:'پودینگ',slug:'pudding',  image:'/img/products/pouding.png',class:'bg-gradient-pink'},
      {id:6,title:'ژله',slug:'jelly',  image:'/img/products/jelly.png',class:'bg-gradient-pink'},
      {id:7,title:'پودینگ فوری',slug:'pudding_fori',  image:'/img/products/pouding-fori.png',class:'bg-gradient-pink'},
      {id:8,title:'کوپا کوپا',slug:'copakopa',  image:'/img/products/copakopa.png',class:'bg-gradient-pink'},
    ];

    return{
      categories
    }
  }
}
</script>


<style scoped>

</style>