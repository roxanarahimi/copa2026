<template>
  <div class="container-fluid m-0 px-0 row justify-content-center bg-1">

    <div class="row justify-content-center " v-if="data">
      <div  class="col-11 col-lg-5  justify-content-center">
        <div class="image text-center w-100  mb-5" style="padding-top: 130px;">
          <img :src="data.image" class="border border-white rounded rounded-3" alt="">
        </div>
      </div>


      <div class="col-lg-11 px-lg-5 row justify-content-center">
        <div class="col-lg-8 mb-3">
          <div class="box p-3">
            <div class="header text-lg-start">
              <img src="/img/making.svg" width="150px" alt="">
              <hr>
              <pre class="w-100" style=" ">
              {{ data.text }}
            </pre>
            </div>
          </div>
        </div>
        <div class="col-lg-4 mb-3">
          <div class="box p-3">
            <div class="header text-lg-start">
              <img src="/img/ingredients.svg" width="150px" alt="">
              <hr>
              <pre class="w-100" >
              {{ data.ingredients }}
            </pre>
            </div>
          </div>
        </div>
      </div>
      <div class="col-lg-11 px-lg-5 row justify-content-center">
        <div class="col-lg-8 mb-3">
          <div class="box p-3">
            <div class="header pb-5 text-lg-start">
              <img src="/img/comments.svg" width="150px" alt="">
              <hr>

            </div>
          </div>
        </div>
        <div class="col-lg-4 mb-3">
          <div class="box p-3">
            <div class="header text-lg-start">
              <img src="/img/sendcomment.svg" width="150px" alt="">
              <hr>
 <div class="row">
              <div class="col-12 mb-3">
                <div class="d-flex justify-content-between">
                  <label for="name">نام</label>
                  <label for="name">name</label>
                </div>
                <div class="">
                  <input type="text" id="name" class="form-control bg-transparent">
                </div>
              </div>
              <div class="col-12 mb-3">
                <div class="d-flex justify-content-between">
                  <label for="email">ایمیل</label>
                  <label for="email">email</label>
                </div>
                <div class="">
                  <input type="text" id="email" class="form-control bg-transparent">
                </div>
              </div>
              <div class="col-12 mb-3">
                <div class="d-flex justify-content-between">
                  <label for="name">نظر شما</label>
                  <label for="name">your comment</label>
                </div>
                <div class="">
                  <textarea type="text" rows="3" id="comment" class="form-control bg-transparent"></textarea>
                </div>
              </div>
              <div class="col-12">
                <div class="btn btn-red d-block">ارسال</div>
              </div>
            </div>
            </div>
          </div>
        </div>
      </div>
      <div class="col-lg-11 px-lg-5 mb-3 row justify-content-center">
       <div class="text-center mb-5">
         <img src="/img/sugg.svg"  width="200px" alt="">
         <p>کوپا با ارائه دستور پخت‌های متنوع، تجربه‌ای لذت‌بخش از طعم‌های ایرانی را به شما هدیه می‌دهد</p>
       </div>
        <div class="row">
          <div v-for="item in randomSuggest" class="col-sm-6 col-md-4 col-lg-3 mb-3">
            <article-card  :data="item" />
          </div>
        </div>
      </div>
    </div>

    <div class="col-10 px-0">
      <the-footer/>
    </div>
  </div>
</template>
<script>
import {computed, onMounted, ref} from "vue";
import ArticleCard from "@/components/ArticleCard.vue";
import NavBar from "@/components/NavBar.vue";
import TheFooter from "@/components/Footer.vue";
import {useRoute, useRouter} from "vue-router";
import App from "@/App.vue";

export default {
  components: {TheFooter, NavBar, ArticleCard},
  setup(){
    const router = useRouter();
    const route = useRoute();
    const url = '';
    const data = ref();
    const suggest = ref([]);
    const getData = (id) => {
      // store.commit('getRecipe',id);
      data.value = App.setup().info.articles.find((el)=>{
        return el.id == id;
      })
      suggest.value = App.setup().info.articles.filter((el)=>{
        return el.id != id && el.article_category_id == data.value.article_category_id;
      })
    }
    onMounted(() => {
      getData(route.params.id);
      console.log(suggest)
      console.log(suggest.value)
      console.log(typeof suggest.value)
    })
    const randomSuggest = computed(() => {
      return [...suggest.value]
          .sort(() => Math.random() - 0.5)
          .slice(0, 4)
    })
    return {
      // data: computed(()=>store.state.recipe),
      data,
      getData, url, router,route, suggest, randomSuggest
    }
  }
}
</script>


<style scoped>
pre {
  overflow: hidden;
  white-space: pre-wrap;
  text-align: justify;
}
hr{
  border-color: lightgray;
}
label{
  font-size: 12px !important;
}
</style>