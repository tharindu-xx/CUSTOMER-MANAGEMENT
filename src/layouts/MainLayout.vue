<template>
  <q-layout view="hHh lpR fff" class="bg-dark text-white font-inter">
    
    <q-header class="bg-black text-white" height-hint="98">
      <q-toolbar class="q-py-md q-px-xl">
        <q-btn flat no-caps no-wrap to="/" class="q-mr-sm">
          <q-icon name="dashboard" color="primary" size="28px" />
          <q-toolbar-title shrink class="text-weight-bold text-h5 q-ml-sm">
            ZeroCRM
          </q-toolbar-title>
        </q-btn>

        <q-space />

        <div class="gt-sm q-gutter-x-md">
          <q-btn flat no-caps label="Home" to="/" class="text-weight-regular" />
          <q-btn flat no-caps label="Features" href="#features" class="text-weight-regular" />
          <q-btn flat no-caps label="Pricing" href="#pricing" class="text-weight-regular" />
          <q-btn flat no-caps label="Contact" href="#contact" class="text-weight-regular" />
        </div>

        <q-space />

        <div class="q-gutter-x-sm row items-center">
            <q-btn flat no-caps label="Log in" class="text-weight-bold gt-xs" />
            <q-btn unelevated color="primary" text-color="white" no-caps label="Get Started" class="text-weight-bold q-px-lg rounded-borders" />
        </div>
      </q-toolbar>
    </q-header>

    <q-page-container>
      <router-view />
    </q-page-container>

    <q-footer class="bg-black text-grey-5 q-py-lg border-top-dark">
      <div class="container q-px-xl">
        <div class="row justify-between items-center">
          <div class="col-12 col-md-4">
             <div class="text-h6 text-white text-weight-bold q-mb-sm">ZeroCRM</div>
             <p class="text-caption">The ultimate customer management solution for modern businesses. Streamline your workflow today.</p>
          </div>
          <div class="col-12 col-md-6 text-right gt-sm">
            <q-btn flat no-caps dense label="Privacy Policy" class="q-mr-md" />
            <q-btn flat no-caps dense label="Terms of Service" />
          </div>
        </div>
        <div class="text-center q-mt-lg text-caption">
          &copy; {{ new Date().getFullYear() }} ZeroCRM. All rights reserved.
        </div>
      </div>
    </q-footer>

  </q-layout>
</template>

<script setup>

</script>

<style scoped>
.font-inter {
  font-family: 'Inter', sans-serif;
}
.border-top-dark {
  border-top: 1px solid #333;
}
</style>
