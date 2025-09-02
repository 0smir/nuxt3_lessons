<script setup>
function enableCustomLayout () {
  setPageLayout('default')
}
definePageMeta({
    layout: 'custom'
});



const route = useRoute();


</script>

<template>
    <div>
        Blog sub page! 
    </div>
    <div>Post id: {{ route.params.id }}</div>
    <div>
      <button @click="enableCustomLayout">Обновить лейаут</button>
    </div>
</template>



<style lang="scss" scoped>

</style>