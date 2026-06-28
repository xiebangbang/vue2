<template>
    <section class="jumbotron">
        <h3 class="jumbotron-heading">Search Github Users</h3>
        <div>
            <input type="text" v-model="keyWord" placeholder="Search Github Users" /> 
            <button @click="searchUsers">Search</button>
        </div>
    </section>
</template>

<script> 
    import axios from 'axios';
    export default {
        name: 'Search',
        data() {
            return {
                keyWord: ''
            }
        },
        methods: {
            searchUsers() {
                this.$bus.$emit('updateListData', {isLoading:true, errMsg:'',users:[],isFirst:false});
                axios.get('https://api.github.com/search/users?q=' + this.keyWord).then(
                    response => {
                        console.log("请求成功了：" + response.data.items)
                        this.$bus.$emit('updateListData', {isLoading:false, errMsg:'',users:response.data.items});
                    },
                    error => {
                        console.log("请求失败了：" + error.message);
                        this.$bus.$emit('updateListData', {isLoading:false, errMsg:error.message,users:[]});
                    }
                )
            }
        }
    }

</script>
