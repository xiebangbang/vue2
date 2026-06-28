<template>
    <li>
        <label>
            <input type="checkbox" :checked="todo.done" @change="handleCheck(todo.id)" />
            <span v-show="!todo.isEdit">{{todo.title}}</span>
            <input type="text" v-show="todo.isEdit" :value="todo.title" @blur="handleUpdate(todo,$event)" ref="inputTitle" />
        </label>
        <button class="btn btn-danger" @click="handleDelete(todo.id)">删除</button>
        <button v-show="!todo.isEdit" class="btn btn-edit" @click="handleEdit(todo)">编辑</button>
    </li>
</template>

<script>
    import pubsub from 'pubsub-js';
    export default {
        name:'MyItem',
        props:['todo'],
        methods:{
            //勾选或取消勾选
            handleCheck(id){
                // this.checkTodo(id)
                this.$bus.$emit('checkTodo',id);
            },
            //删除
            handleDelete(id){
                // this.deleteTodo(id)
                // this.$bus.$emit('deleteTodo',id);
                pubsub.publish('deleteTodo',id);
            },
            //编辑
            handleEdit(todo){
                if(todo.hasOwnProperty('isEdit')){
                    todo.isEdit = true;
                }else{
                    this.$set(todo,'isEdit',true);
                }
                this.$nextTick(()=>{
                    this.$refs.inputTitle.focus();
                })
            },
            handleUpdate(todo,event){
                todo.isEdit = false;
                if(!event.target.value.trim()) return alert('输入不能为空！')
                this.$bus.$emit('updateTodo',todo.id,event.target.value);
            }
        }
    }
</script>

<style>
    /*item*/
    li {
        list-style: none;
        height: 36px;
        line-height: 36px;
        padding: 0 5px;
        border-bottom: 1px solid #ddd;
    }

    li label {
        float: left;
        cursor: pointer;
    }

    li label li input {
        vertical-align: middle;
        margin-right: 6px;
        position: relative;
        top: -1px;
    }

    li button {
        float: right;
        display: none !important;
        margin-top: 3px;
        margin-left: 5px;
    }

    li:before {
        content: initial;
    }

    li:last-child {
        border-bottom: none;
    }
	li:hover{
		background-color: #ddd;
	}
	
	li:hover button{
		display: block !important;
	}
</style>