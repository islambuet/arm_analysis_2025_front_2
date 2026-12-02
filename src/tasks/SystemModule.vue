<template>
    <div style="min-height: 100px;background-color: #dee7ec;padding: 10px; ">
      <template v-if="item.exists" v-for="(module, index) in item.module.children">
        <table style="width: 100%;border-spacing: 2px;border-collapse: separate;">
          <tbody>
          <tr v-if="module.type=='MODULE'">
            <td>{{module.name}}</td>
          </tr>
          <tr v-if="module.type=='TASK'">
            <td style="background-color:#f9f9f9; "><router-link :to="'/'+module.url"><img v-bind:src="globalVariables.baseUrl+'theme/images/arrow-right.gif'" alt="arrow">{{ module.name}}</router-link></td>
          </tr>
          <tr v-if="module.children">
            <td style="background-color: #f9f9f9;padding: 5px;border: 1px solid #8cacbb;width: 50%">
              <template v-for="(task, i) in module.children">
                <div v-if="i%2==0">
                  <router-link v-if="task.type=='TASK'" :to="'/'+task.url"><img v-bind:src="globalVariables.baseUrl+'theme/images/arrow-right.gif'" alt="arrow">{{ task.name}}</router-link>
                  <div v-else>++++{{task.name}} (4th layer module)</div>
                </div>
              </template>
            </td>
            <td style="background-color: #f9f9f9;padding: 5px;border: 1px solid #8cacbb;width: 50%">
              <template v-for="(task, i) in module.children">
                <div v-if="i%2==1">
                  <router-link v-if="task.type=='TASK'" :to="'/'+task.url"><img v-bind:src="globalVariables.baseUrl+'theme/images/arrow-right.gif'" alt="arrow">{{ task.name}}</router-link>
                  <div v-else>++++{{task.name}} (4th layer module)</div>
                </div>
              </template>
            </td>
          </tr>
          </tbody>
        </table>
      </template>


    </div>
</template>
<script setup>
    import globalVariables from "@/assets/globalVariables";
    import systemFunctions from "@/assets/systemFunctions";
    import toastFunctions from "@/assets/toastFunctions";
    import labels from '@/labels'
    import {useRouter} from 'vue-router';
    import {reactive, watch} from "vue";
    import {useRoute} from "vue-router/dist/vue-router";
    const route =useRoute()
    const router =useRouter()
    let item=reactive({
      id:0,
      exists:false,
      module:{},
    })
    const routing=async ()=>{
      let index=route.params['index'];
      if(globalVariables.user.tasks.tasksTree[index])
      {
        item.id=globalVariables.user.tasks.tasksTree[index]['id']
        let module=globalVariables.user.tasks.tasksTree[index];
        item.module=module;
        item.exists=true;
      }
      else{
        item.id=0;
        item.module={}
        item.exists=false;
      }
      //getItem();
      console.log(item)

    }
    watch(route, () => {
      routing();
    })
    routing();
</script>

