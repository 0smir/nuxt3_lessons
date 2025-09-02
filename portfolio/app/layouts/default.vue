<script setup>
   
</script>
<template>
    <div>
        <header class="header">
        <ul>
            <li>
            <NuxtLink to="/">Home</NuxtLink>
            </li>
            <li><NuxtLink to="/about">About</NuxtLink></li>
            <li><NuxtLink to="/blog">Blog</NuxtLink></li>
        </ul>
        </header>
        <slot />
    </div>
</template>



<style lang="css">
.header {
  display: flex;
  justify-content: center;
  width: 100%;
  padding: 15px;
  border-bottom: 1px solid gray;
}
ul {
  display: flex;
  padding: 0;
  margin: 0 auto;
  list-style: none;
}
li {
  margin-right: 10px;
}
li:last-of-type {
  margin-right: 0;
}
</style>