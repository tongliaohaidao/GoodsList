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
        >
    <div
    class="text" 
    v-else
    @dblclick="handleClick"
    >茶具</div>

  </div>
</template>

<script>

export default {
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