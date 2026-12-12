<template>
      <Header/>
<!--      <SidebarLeft/>-->
      <div id="system_content">                    
        <router-view/>
      </div>
</template>
<script setup>
  import Header from "./Header.vue";
  import SidebarLeft from "./SidebarLeft.vue";
  $(document).ready(async function()
  {
    //$('#system_content').css("padding-top", $('#system_top_bar').height()+20);
  })
</script>