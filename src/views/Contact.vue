
<template>
  <div class="row container-fluid m-0 justify-content-center bg-1" style="padding-top:200px">

    <div class="row p-0 m-0 col-8 justify-content-center mb-4">
      <div class="col-md-6"><img src="/img/contact.png" class="w-100" alt=""></div>
      <div class="col-md-6"><img src="/img/phone.png" class="w-100" alt=""></div>
    </div>

    <div class="row p-0 m-0 col-12 justify-content-center">
      <div class="col-md-4 row mb-3 justify-content-center">
        <div class="box p-3">
          <img class="w-100" src="/img/ca.svg" alt="">
          <hr>
          <div class="row m-0 align-self-end">
            <div class="col-md-6 px-1 mb-2">
              <div class="neshan">
                <img src="/img/Neshan%20Text%20Container.svg" alt="">
                <img src="/img/Website%20&%20Application.png" alt="">
              </div>
            </div>
            <div class="col-md-6 px-1 mb-1">
              <div class="balad">
                <img src="/img/Balad%20Text%20Container.svg" alt="">
                <img src="/img/Website%20&%20Application%20(1).png" alt="">
              </div>
            </div>
          </div>
          <div style="height: 385px; overflow-x: hidden;border-radius:10px;text-align:center">
            <img class="" src="/img/map.png" height="100%" width="auto" alt="">
          </div>
          <div class="address mt-3 align-self-start">
            <p class="fs-14 text-start">ایران، تهران، گیشا، خیابان بلوچستان، پلاک ۵۸</p>
            <p class="en fs-12 text-end">Iran, Tehran, Gisha, Boluchestan Street, No. 58</p>
          </div>
        </div>
      </div>
      <div class="col-md-8 row justify-content-center">
        <div class="col-12 mb-3">
          <div class="box p-3">
            <img class="w-100" src="/img/cm.svg" alt="">
            <hr>
            <div class="row">
              <div class="col-md-6 mb-3">
                <div class="d-flex justify-content-between">
                  <label for="name">نام</label>
                  <label for="name">name</label>
                </div>
                <div class="">
                  <input type="text" id="name" class="form-control">
                </div>
              </div>
              <div class="col-md-6 mb-3">
                <div class="d-flex justify-content-between">
                  <label for="email">ایمیل</label>
                  <label for="email">email</label>
                </div>
                <div class="">
                  <input type="text" id="email" class="form-control">
                </div>
              </div>
              <div class="col-12 mb-3">
                <div class="d-flex justify-content-between">
                  <label for="name">پیام شما</label>
                  <label for="name">your message</label>
                </div>
                <div class="">
                  <textarea type="text" rows="1" id="message" class="form-control"></textarea>
                </div>
              </div>
              <div class="col-12">
                <div class="btn btn-red d-block">ارسال</div>
              </div>
            </div>

          </div>
        </div>
        <div class="col-md-6 mb-4">
          <div class="box p-3 d-grid">
            <img class="w-100" src="/img/cc.svg" alt="">
            <hr>
            <div class="align-self-end">
              <div class="contact mb-3">
                <div class="text-start">
                  <p>دفتر مرکزی</p>
                  <p class="en fs-12">Head Office</p>
                </div>
                <div class="d-grid ">
                  <p class="en align-sel-center mt-2">+9821 41 638 000</p>
                </div>
              </div>
              <div class="contact mb-3">
                <div class="text-start">
                  <p>دفتر پخش</p>
                  <p class="en fs-12">Distribution Office</p>
                </div>
                <div class="d-grid h-100">
                  <p class="en align-sel-center mt-2">+9821 889 7609 1-4</p>
                </div>
              </div>
              <div class="contact mb-3 mb-md-0">
                <div class="text-start">
                  <p>ایمیل</p>
                  <p class="en fs-12">Email</p>
                </div>
                <div class="d-grid h-100">
                  <p class="en align-sel-center mt-2">info@amadehlaziz.com</p>
                </div>
              </div>
            </div>
          </div>
        </div>
        <div class="col-md-6 mb-4">
          <div class="box p-3">
            <img class="w-100" src="/img/cs.svg" alt="">
            <hr>
            <div class="align-self-end">
              <div class="contact d-flex justify-content-between mb-3">
                <div class="d-grid h-100">
                  <img class="mx-auto align-self-center" src="/img/instagram.svg" alt="">
                </div>
                <div class="text-start">
                  <p>instagram</p>
                  <p class="en fs-12">mycopa</p>
                </div>

              </div>
              <div class="contact d-flex justify-content-between mb-3">
                <div class="d-grid h-100">
                  <img class="mx-auto align-self-center" src="/img/send-2.svg" alt="">
                </div>
                <div class="text-start">
                  <p>instagram</p>
                  <p class="en fs-12">mycopa</p>
                </div>

              </div>
              <div class="contact d-flex justify-content-between">
                <div class="d-grid h-100">
                  <img class="mx-auto align-self-center" src="/img/facebook.svg" alt="">
                </div>
                <div class="text-start">
                  <p>instagram</p>
                  <p class="en fs-12">mycopa</p>
                </div>

              </div>

            </div>
          </div>
        </div>
      </div>
    </div>

  </div>
</template>
<script>

</script>


<style scoped>
.box{
  background: linear-gradient(180deg, #FFFFFF 0%, rgba(255, 255, 255, 0.29) 100%);
  border:1px solid white;
  border-radius: 24px;
}input[type=text], textarea {
   background-color: transparent;
   border-width: 0 0 1px 0;
   border-radius: 0;
 }

label {
  color: gray;
  margin-bottom: -5px;
}

.form-control:focus {

  outline: 0 !important;
  box-shadow: none !important;
  background-color: transparent;
  border-color: darkgray
}
</style>