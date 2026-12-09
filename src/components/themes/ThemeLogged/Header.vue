<template>
  <header id="system_top_bar" class="d-print-none">
    <div class="tabs">
      <router-link to="/" class="menu_tab" data-selected="1">{{labels.get('label_dashboard')}}</router-link>
      <template v-for="(menu, index) in globalVariables.user.tasks.tasksTree">
<!--        <button type="button" class="menu_tab">{{getName(menu)}}</button>-->
<!--        <a v-if="menu.type=='MODULE'" class="menu_tab">{{getName(menu)}}</a>-->
        <router-link class="menu_tab" data-selected="0" v-if="menu.type=='MODULE'" :to="'/system_module/'+index">{{ getName(menu)}}</router-link>
        <router-link class="menu_tab" data-selected="0" v-else :to="'/'+menu.url">{{ getName(menu)}}</router-link>
<!--        <router-link class="menu_tab" v-else :to="{ path: '/'+menu.url, query: { refresh: Date.now() } }">{{ getName(menu)}}</router-link>-->
      </template>
    </div>
    <div class="row logoutBar m-0">
      <div class="col-6">
        Malik Group | {{globalVariables.user.name}}
      </div>
      <div class="col-6 text-right">
        <router-link to="/user/profile"><i class="bi bi-person-square"></i> {{labels.get('label_profile_settings')}}</router-link>
        <a href="#" class="system_ajax ml-2" v-on:click.prevent="logout"><i class="icon-mid bi bi-power me-2"></i> {{labels.get('label_logout')}}</a>
      </div>
    </div>
</header>

</template>
<script setup>
    import globalVariables from "@/assets/globalVariables";
    import systemFunctions from "@/assets/systemFunctions";
    import labels from '@/labels' 
    import {useRouter} from 'vue-router';
    import axios from 'axios';
    import menuLabels from "@/labels/menu";
    const router =useRouter()
    console.log( globalVariables.user.tasks.tasksTree)
    const getName=(menu)=>{
      return menuLabels[menu.name] ? (menuLabels[menu.name][globalVariables.language]?menuLabels[menu.name][globalVariables.language]: menu.name) : menu.name;
      //return menu.name;
    }

    const logout=()=>{            
        axios.get('/user/logout')
        .then(response => {
          //TODO if response has no error
          globalVariables.logout();
          router.push("/login");
        })
    }
</script>