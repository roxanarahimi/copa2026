<template>
  <div class="container-fluid  p-0 m-0 bg-gradient-main w-100" >
    <div class="cat_bg w-100">
    <div class="row p-5 justify-content-center" style="padding-top:120px !important">
      <div v-for="p in products" class="col-12 col-md-6 col-lg-4 p-5">
        <div class="row rounded rounded-circle  mx-auto w-100" style="background: radial-gradient(
        circle,
        #ffffff 0%,
        rgba(255, 255, 255, 0.8) 35%,
        rgba(255,255,255,0.14) 60%,
        rgba(255, 255, 255, 0) 100%
    ); width: 70%;">
          <img :src="p.image" width="100%"  alt="">
          <p class="w-100 text-center" style="font-family: IranYekanExtraBlack !important">{{ cat.title }} با طعم  {{  p.flavor}}</p>
        </div>
       </div>
    </div>
    </div>
  </div>
  <the-footer />

</template>
<script>
import TheFooter from "@/components/Footer.vue";
import {onBeforeMount, ref} from "vue";
import {useRoute} from "vue-router";

export default {
  components: {TheFooter},
  setup() {
    const categories = [
      {id:1,title:'اوکوپا',slug:'ocopa', image:'/img/products/ocopa.png',
        products:[
          {id:1,category_id:1,image:'/img/products/ocopa vanila.webp',flavor:'وانیل'},
          {id:2,category_id:1,image:'/img/products/ocopa cocoa.webp',flavor:'شکلات'},
          {id:3,category_id:1,image:'/img/products/ocopa coconut.webp',flavor:'نارگیل'},
        ]
      },
      {id:2,title:'شکلات صبحانه',slug:'chocolate', image:'/img/products/chocolate.png',
        products:[
          {id:4,category_id:2,image:'/img/products/COPA CREAM 300 .webp',flavor:'فندق'}
        ]
      },
      {id:3,title:'بیسکوئیت',slug:'wheat', image:'/img/products/wheat.png',
        products:[
          {id:5,category_id:3,image:'/img/products/orange.webp',flavor:'پرتقال'},
          {id:6,category_id:3,image:'/img/products/coconut.webp',flavor:'نارگیل'}
        ]
      },
      {id:4,title:'ویفر',slug:'wafer',  image:'/img/products/vifer.png',
        products:[
          {id:7,category_id:4,image:'/img/products/orange3.webp',flavor:'پرتقال'},
          {id:7,category_id:4,image:'/img/products/dark.webp',flavor:'شکلات تلخ'},
          {id:7,category_id:4,image:'/img/products/hazelnut.webp',flavor:'فندق'},
          {id:7,category_id:4,image:'/img/products/coconut3.webp',flavor:'نارگیل'},
          {id:7,category_id:4,image:'/img/products/milk.webp',flavor:'شیر'}
        ]
      },
      {id:5,title:'پودینگ',slug:'pudding',  image:'/img/products/pouding.png',
        products:[
          {id:8,category_id:5,image:'/img/products/pudding vanilla.webp',flavor:'وانیل'},
          {id:8,category_id:5,image:'/img/products/pudding strawberry.webp',flavor:'توت فرنگی'},
          {id:8,category_id:5,image:'/img/products/pudding chocolate.webp',flavor:'شکلات'},
          {id:8,category_id:5,image:'/img/products/pudding coffee.webp',flavor:'قهوه'},
          {id:8,category_id:5,image:'/img/products/pudding saffron.webp',flavor:'زعفران'},

        ]
      },
      {id:6,title:'ژله',slug:'jelly',  image:'/img/products/jelly.png',

        products:[
          {id:9,category_id:6,image:'/img/products/aloevera.webp',flavor:'الوئه ورا'},
          {id:9,category_id:6,image:'/img/products/banana.webp',flavor:'موز'},
          {id:9,category_id:6,image:'/img/products/black berry.webp',flavor:'توت سیاه'},
          {id:9,category_id:6,image:'/img/products/blue berry.webp',flavor:'بلوبری'},
          {id:9,category_id:6,image:'/img/products/cantol.webp',flavor:'طالبی'},
          {id:9,category_id:6,image:'/img/products/cherry.webp',flavor:'گیلاس'},
          {id:9,category_id:6,image:'/img/products/cola.webp',flavor:'نوشابه'},
          {id:9,category_id:6,image:'/img/products/grape.webp',flavor:'انگور'},
          {id:9,category_id:6,image:'/img/products/kiwi.webp',flavor:'کیوی'},
          {id:9,category_id:6,image:'/img/products/mango.webp',flavor:'انبه'},
          {id:9,category_id:6,image:'/img/products/orange4.webp',flavor:'پرتقال'},
          {id:9,category_id:6,image:'/img/products/peach.webp',flavor:'هلو'},
          {id:9,category_id:6,image:'/img/products/pamegrante.webp',flavor:'انار'},
          {id:9,category_id:6,image:'/img/products/strawberry.webp',flavor:'توت فرنگی'},
          {id:9,category_id:6,image:'/img/products/watermelon.webp',flavor:'هندوانه'},

        ]
      },
      {id:7,title:'پودینگ فوری',slug:'pudding_fori',  image:'/img/products/pouding-fori.png',
        products:[
          {id:9,category_id:6,image:'/img/products/vanilla fori .webp',flavor:'وانیل'},
          {id:9,category_id:6,image:'/img/products/banana fori .webp',flavor:'موز'},
          {id:9,category_id:6,image:'/img/products/strawberry fori .webp',flavor:'توت فرنگی'},
          {id:9,category_id:6,image:'/img/products/cocoa fori .webp',flavor:'شکلات'},
          {id:9,category_id:6,image:'/img/products/coffee fori .webp',flavor:'قهوه'},        ]
      },
      {id:7,title:'کوپا کوپا',slug:'copakopa',  image:'/img/products/copakopa.png',
        products:[
          {id:9,category_id:7,image:'/img/products/COPA KOPA DARK.webp',flavor:'شکلات تلخ'},
          {id:9,category_id:7,image:'/img/products/COPA KOPA MILK.webp',flavor:'شیر'},

          ]
      },

    ];
    const products = ref ()
    const route = useRoute()
    const cat = categories.find((el)=>{
      return el.slug === route.params.slug;
    })
    onBeforeMount(()=>{
      products.value = cat.products;
    })
    return {
      categories,products,route,cat,
    }
  }
}
</script>

<style scoped>

</style>