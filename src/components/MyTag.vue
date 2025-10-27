<template>
  <div class="my-tag">
        <input 
        type="text" 
        class="input" 
        placeholder="输入标签" 
        v-if="isEdit"
        v-focus
        ref="inp"
        @blur="isEdit=false"
        @keyup.enter="handleEnter"
        :value="value"
        >
    <div
    class="text" 
    v-else
    @dblclick="handleClick"
    >{{ value }}</div>

  </div>
</template>

<script>

export default {
    props:{
        value:String
    },
    data(){
        return {
            isEdit:false
        }
    },
    methods:{
        handleClick(){
            // 双击后，显示输入框
            this.isEdit = !this.isEdit
            //等dom更新完，再获取焦点
            // this.$nextTick(()=>{
            //     // 获取焦点
            //     this.$refs.inp.focus()
            // })
        },
        handleEnter(e){
            if(e.target.value.trim()==='')return alert('标签内容不能为空')
            // 子传父，将回车时，输入框的内容提交给父组件更新
            // 由于父组件是v-model，触发事件，需要触发input 事件
            this.$emit('input',e.target.value)
            // 提交完成关闭输入框
            this.isEdit = false
        }
    }
}
</script>

<style lang="less" scoped>
.my-tag {
    cursor: pointer;
    .input {
        appearance: none;
        outline: none;
        border: 1px solid #ccc;
        width: 100px;
        height: 40px;
        box-sizing: border-box;
        padding: 10px;
        color: #666;
        &::placeholder {
          color: #666;
            }
    }
}
</style>