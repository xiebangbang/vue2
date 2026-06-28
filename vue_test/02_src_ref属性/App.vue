<template>
  <div id="app">
    <h1 ref="title">{{ msg }}</h1> 
    <button ref="btn" @click="showName">点我输出上方的DOM元素</button>
    <School ref="sch"></School>
  </div>
</template>

<script>

import School from './components/School.vue'

export default {
  name: 'App',
  components: {
    School
  },
  data(){
    return {
      msg: 'Hello Vue'
    }
  },
  methods: {
    showName(){
      console.log(this.$refs.title)
      console.log(this.$refs.btn)
      console.log(this.$refs.sch)
    }
  }
}
</script>
