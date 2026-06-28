<template>
    <div>
		<h2>{{msg}}</h2>
		<h2>学生姓名：{{name}}</h2>
		<h2>学生性别：{{sex}}</h2>
		<h2>学生年龄：{{myAge}}</h2>
		<button @click="updateStu">点我修改学生信息</button>
	</div>
</template>

<script>
    export default {
		name:'Student',
		data(){
			return {
				msg: 'hello vue!',
				myAge:this.age -1
			}
		},
		//第一种写法
		props:['name','age','sex'],
		//第二种写法
		/* props:{
			name:String,
			age:Number,
			sex:Boolean
		}, */
		//第三种写法
		/* props:{
			name:{
				type:String,
				required:true,
				default:'张三'
			},
			age:{
				type:Number,
				required:false,
				default:18
			},
			sex:{
				type:Boolean,
				default:false
			}
		}, */

		methods:{
			updateStu(){
				this.myAge --;
			}
		}
	}
</script>