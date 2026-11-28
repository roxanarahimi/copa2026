<template>
  <div class="container-fluid p-0 m-0">
    <div v-for="(item,index) in products " :key="index">
      <div class="row p-0 m-0 vh-100 w-100 flex-row" :class="{'flex-lg-row-reverse justify-content-end': index%2===1,'justify-content-end': index%2===0}" :style="item.style">
        <div class="col-md-6 row d-grid h-1 h-100 p-0 m-0">
          <div class="col-md-7 align-self-center mx-auto text-light px-4 p-md-0">
            <h3 class="mb-3" style="font-family: 'IranYekan extrabold' !important;">{{item.titre}}</h3>
            <p class="text-justify">{{item.text}}</p>
          </div>
        </div>
        <div class="col-md-6 p-0 ps-md-5 m-0 d-grid h-2 h-100 p-0 m-0 overflow-y-hidden">
          <img :src="item.image" class="w-100 align-self-end d-none d-md-block mt-5" alt="">
          <img :src="item.imagem" class="w-100 align-self-end d-md-none" alt="">
        </div>
      </div>
    </div>
  </div>
  <the-footer />

</template>
<script>
import TheFooter from "@/components/Footer.vue";

export default {
  components: {TheFooter},
  setup() {
    const products = [
      {
        image: '/img/ocopa-white.png',
        imagem: '/img/ocopa-white-m.png',
        titre: 'این شروع یه بازی خوش‌طعمه',
        style: 'background: radial-gradient(100% 115.67% at 100% 0%, #5E94F5 0%, #2058BD 100%);',
        details: ['', ''],
        link: '',
        text: 'وقتی زندگی پر از لحظه‌های تکراریه، یه گاز از اوکوپا میتونه شروع یه بازی تازه باشه ، بازی اوکوپا از دل مواد اولیه با کیفیت و پودر کاکائوی واقعی بیرون میاد و بهت یه بافت ترد و هیجان‌انگیز میده ،تا بهت یادآوری می‌کنه که بازی زندگی میتونه به خوشمزگی این بیسکوئیت کرمدار شکلاتی باشه'
      },
      {
        image: '/img/ocopa-brown.png',
        imagem: '/img/ocopa-brown-m.png',
        titre: 'اوکوپا برنده بازی طعم‌هاست',
        style: 'background: radial-gradient(76.51% 128.79% at 76.51% 40.33%, #C88D85 0%, #5E3833 100%)',
        details: ['', ''],
        link: '',
        text: 'این بازی میتونه طعم‌های متفاوتی داشته باشه... میتونه پر هیجان و پر از طعم باشه یا فقط به اندازه بهونه‌ای برای خندیدن.برای همین اوکوپا تو طعم‌های مختلف تولید شد\n' +
            'شکلاتی و اورجینال برای داشتن یه روز قشنگ تا هر بار حس پیروزی رو تجربه کنید\n' +
            'نارگیلی برای وقتی که میخوای شیرینی بازی کردن یادت نره\n' +
            'آلبالویی و پرتغالی هم که طعم ترش و شیرینِش، حس شیطنت و لحظه‌های پرانرژی رو تو هر گاز زنده میکنه'
      },
      {
        image: '/img/ocopa-pink.png',
        imagem: '/img/ocopa-pink-m.png',
        titre: 'همراه همیشگی بازی',
        style: 'background: radial-gradient(76.69% 88.66% at 23.31% 48.44%, #FF80AC 0%, #BD2057 100%)',
        details: ['', ''],
        link: '',
        text: 'فرقی نداره کجایی یا با کی‌؛ بدون اوکوپا نمیشه\n' +
            'برای همین تو بسته بندی‌های مختلف تولید شده\n' +
            'از بسته‌ی اصلی 90 گرمی برای روزهای هیجان انگیز\n' +
            'تا بسته‌های ۴۰ گرمی، ۲۴ عددی، ۱۲ عددی و ۵ عددی\n' +
            'که فعلا فقط با طعم‌های محبوب شکلاتی و اورجینال تولید شده'
      },
      {
        image: '/img/ocopa-orange.png',
        imagem: '/img/ocopa-orange-m.png',
        titre: 'یه طعم جهانی، از اینجا تا هرجا',
        style: 'background: radial-gradient(76.51% 128.79% at 76.51% 40.33%, #FFC87B 0%, #D7820D 100%)',
        details: ['', ''],
        link: '',
        text: 'اوکوپا از دل لحظه‌های ساده شروع شد\n' +
            'و حالا تو مسیر جهانی شدنه و طعمش، لبخند به صورت خیلیا اورده\n' +
            'حالا هرجا که باشی،\n' +
            'یه اوکوپا کنارته تا یادت بندازه:\n' +
            'زندگیتو بازی کن.'
      },
    ];
    return {
      products
    }
  }
}
</script>

<style scoped>

</style>