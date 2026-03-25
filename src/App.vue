<template>
  <div>
    <router-link to="/"> Home || </router-link>
    <router-link :to="{ name: 'About' }">  About ||</router-link>
    <router-link :to="{ name: 'Contact' }">  Contact || </router-link>
    <router-link :to="{ name: 'Jobs' }">  Jobs </router-link>
    <router-view></router-view>
  </div>
</template>