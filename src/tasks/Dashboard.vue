<template>
  <div id="dashboard_menu" style="position: sticky;top:0;z-index: 10000;background-image: linear-gradient(128deg,#FEDDA7 0%,#D0CC9F 16%,#9FBA9B 33%,#78AB94 50%,#75AB93 100%)">
      <nav class="dashboard_tabs"  style="--tabfs: 14.5px;background: rgba(255,255,255,.50)">
        <button class="dashboard_tab" @click="goDashboardMenu('overview',$event)" aria-selected="true">Overview</button>
        <button class="dashboard_tab" @click="goDashboardMenu('loc',$event)" aria-selected="false">Location</button>
        <button class="dashboard_tab" @click="goDashboardMenu('map',$event)" aria-selected="false">BD Map</button>
        <button class="dashboard_tab" @click="goDashboardMenu('crop',$event)" aria-selected="false">Crops &amp; Varieties</button>
        <button class="dashboard_tab" @click="goDashboardMenu('team',$event)" aria-selected="false">Sales Team</button>
        <button class="dashboard_tab" @click="goDashboardMenu('dist',$event)" aria-selected="false">Distributor</button>
        <button class="dashboard_tab" @click="goDashboardMenu('dealer',$event)" aria-selected="false">Dealer</button>
        <button class="dashboard_tab" @click="goDashboardMenu('mkt',$event)" aria-selected="false">Market Size</button>
        <button class="dashboard_tab" @click="goDashboardMenu('coll',$event)" aria-selected="false">Collection</button>
        <button class="dashboard_tab" @click="goDashboardMenu('stock',$event)" aria-selected="false">Stock</button>
        <button class="dashboard_tab" @click="goDashboardMenu('analysis',$event)" aria-selected="false">Analysis</button>
        <button class="dashboard_tab" @click="goDashboardMenu('aging',$event)" aria-selected="false">Credit Aging</button>
        <button class="dashboard_tab" @click="goDashboardMenu('ret',$event)" aria-selected="false">Sales Return</button>
        <button class="dashboard_tab" @click="goDashboardMenu('cal',$event)" aria-selected="false">Crop Calendar</button>
        <button class="dashboard_tab" @click="goDashboardMenu('notes',$event)" aria-selected="false">Notes</button>
        <button class="dashboard_tab" @click="goDashboardMenu('users',$event)" aria-selected="false">Users</button>
      </nav>
  </div>
  <div id="dashboard_filters" style="background: rgba(255,255,255,.62);padding: 10px">
    <div class="row">
      <div class="col-12">
        <div class="input-group">
          <button type="button" class="mr-2 mb-2 btn btn-sm bg-gradient-success" @click="toggoleFilterPanel"> Hide / Show Filter </button>
        </div>
      </div>
    </div>
    <form id="formDetailsSearch">
      <div class="row">
        <div class="col-xl-1 col-md-2 col-6">
          <label>{{labels.get('label_part_name')}}</label>
          <div class="input-group">
            <select id="dashboard_search_part_id" class="form-control" name="options[part_id]">
              <option value="">{{labels.get('label_select')}}</option>
            </select>
          </div>
        </div>
        <div class="col-xl-1 col-md-2 col-6">
          <label>{{labels.get('label_area_name')}}</label>
          <div class="input-group">
            <select id="dashboard_search_area_id" class="form-control" name="options[area_id]">
              <option value="">{{labels.get('label_select')}}</option>
            </select>
          </div>
        </div>
        <div class="col-xl-1 col-md-2 col-6">
          <label>{{labels.get('label_territory_name')}}</label>
          <div class="input-group">
            <select id="dashboard_search_territory_id" class="form-control" name="options[territory_id]">
              <option value="">{{labels.get('label_select')}}</option>
            </select>
          </div>
        </div>
        <div class="col-xl-1 col-md-2 col-6">
          <label>{{labels.get('label_distributor_name')}}</label>
          <div class="input-group">
            <select id="dashboard_search_distributor_id" class="form-control" name="options[distributor_id]">
              <option value="">{{labels.get('label_select')}}</option>
            </select>
          </div>
        </div>
        <div class="col-xl-1 col-md-2 col-6">
          <label>{{labels.get('label_dealer_id')}}</label>
          <div class="input-group">
            <select id="dashboard_search_dealer_id" class="form-control" name="options[dealer_id]">
              <option value="">{{labels.get('label_select')}}</option>
            </select>
          </div>
        </div>
      </div>
      <div class="row mt-2">
        <div class="col-xl-1 col-md-2 col-6">
          <label>{{labels.get('label_crop_name')}}</label>
          <div class="input-group">
            <select id="dashboard_search_crop_id" class="form-control" name="options[crop_id]">
              <option value="">{{labels.get('label_select')}}</option>
            </select>
          </div>
        </div>
        <div class="col-xl-1 col-md-2 col-6">
          <label>{{labels.get('label_crop_type_name')}}</label>
          <div class="input-group">
            <select id="dashboard_search_crop_type_id" class="form-control" name="options[crop_type_id]">
              <option value="">{{labels.get('label_select')}}</option>
            </select>
          </div>
        </div>
        <div class="col-xl-1 col-md-2 col-6">
          <label>{{labels.get('label_variety_id')}}</label>
          <div class="input-group">
            <select id="dashboard_search_variety_id" class="form-control" name="options[variety_id]">
              <option value="">{{labels.get('label_select')}}</option>
            </select>
          </div>
        </div>
        <div class="col-xl-1 col-md-2 col-6">
          <label>{{labels.get('label_pack_size_id')}}</label>
          <div class="input-group">
            <select id="dashboard_search_pack_size_id" class="form-control" name="options[pack_size_id]">
              <option value="">{{labels.get('label_select')}}</option>
            </select>
          </div>
        </div>
        <div class="col-xl-8 col-12">
          <div class="row">
            <div class="col-md-2 col-6">
              <label>{{labels.get('label_fiscal_year')}}</label>
              <div class="input-group">
                <select id="dashboard_search_fiscal_year" class="form-control" name="options[fiscal_year]">
                  <option value="">{{labels.get('label_select')}}</option>
                </select>
              </div>
            </div>
            <div class="col-md-3 col-6">
              <label>Season/Month</label>
              <div class="input-group">
                <select id="dashboard_search_season_month" class="form-control">
                  <option value="">{{labels.get('label_select')}}</option>
                </select>
              </div>
            </div>
            <div class="col-md-2 col-6">
              <label>Date From</label>
              <div class="input-group">
                <input id="dashboard_search_date_from" type="date" class="form-control" name="options[date_from]">
              </div>
            </div>
            <div class="col-md-2 col-6">
              <label>Date To</label>
              <div class="input-group">
                <input id="dashboard_search_date_to" type="date" class="form-control" name="options[date_to]">
              </div>
            </div>
            <div class="col-md-3 col-6">
              <label>&nbsp;</label>
              <div class="input-group">
                <button type="button" class="mr-2 mb-2 btn btn-sm bg-gradient-success" @click="initializeSearchFields"><i class="bi bi-plus-circle"></i> Reset Filter </button>
              </div>
            </div>
          </div>
        </div>
      </div>
    </form>

  </div>
    <div>
        <section id="description" class="card">
            <div class="card-header">
                <h4 class="card-title">{{ labels.get('label_welcome') }}</h4>
            </div>
            <div class="card-content">
                <div class="card-body">
                    <div class="card-text">
                      Under Construction<br>
                      <br>
                      <br>
                      <br>
                      <br>
                      <br>
                      <br>
                      <br>
                      <br>
                      <br>
                      <br>
                      <br>
                      <br>
                      <br>
                      <br>
                      <br>
                      <br>
                      <br>
                      <br>
                      <br>
                      <br>
                      <br>
                      <br>
                      <br>
                      <br>
                      <br>
                      <br>
                      <br>
                      <br>
                      <br>
                      <br>
                      <br>
                      <br>
                      <br>
                      <br>
                      <br>
                      <br>
                      <br>
                      <br>
                      <br>
                      <br>
                      <br>
                      <br>
                      <br>
                      <br>
                      <br>
                      <br>
                      <br>
                      <br>
                      <br>
                      <br>
                      <br>
                      <br>
                      <br>
                      <br>
                      <br>
                      <br>
                      <br>
                      <br>
                      <br>
                      <br>
                      <br>
                      <br>
                      <br>
                      <br>
                      <br>
                      <br>
                      <br>
                      {{globalVariables.user.name}}><br>
                    </div>
                </div>
            </div>
        </section>
        <!--/ Description -->
    </div>
</template>
<script setup>
    import globalVariables from "@/assets/globalVariables";
    import systemFunctions from "@/assets/systemFunctions";
    import toastFunctions from "@/assets/toastFunctions";
    import labels from '@/labels'
    import {useRouter} from 'vue-router';
    import axios from "axios";
    import {reactive} from "vue";
    const router =useRouter()
    let taskData=reactive({
      api_url:'/user',

      analysis_years:[],
      location_parts:[],
      location_areas:[],
      location_territories:[],
      distributors:[],
      dealers:[],

      crops:[],
      crop_types:[],
      varieties:[],
      pack_sizes :[],
      user_locations:{},
    })
    const getPartDropdownHtml=(user_part_id=0,selected=0)=>{
      let html='<option value="">'+labels.get('label_select')+'</option>';
      if(user_part_id>0){
        html='<option value="'+user_part_id+'">'+taskData.location_parts.find(temp=>temp.id==user_part_id)?.name+'</option>';
      }
      else{
        for(let i in taskData.location_parts){
          let location=taskData.location_parts[i];
          html+=('<option value="'+location['id']+'"'+(selected==location['id']?'selected':'')+' >'+location['name']+'</option>');
        }
      }

      return html;
    }
    const getAreaDropdownHtml=(part_id,user_area_id=0,selected=0)=>{
      let html='<option value="">'+labels.get('label_select')+'</option>';
      if(user_area_id>0){
        html='<option value="'+user_area_id+'">'+taskData.location_areas.find(temp=>temp.id==user_area_id)?.name+'</option>';
      }
      else{
        for(let i in taskData.location_areas){
          let location=taskData.location_areas[i];
          if(location['part_id']==part_id){
            if(location['status']=='Active') {
              html += ('<option value="' + location['id'] + '"' + (selected == location['id'] ? 'selected' : '') + ' >' + location['name'] + '</option>');
            }
          }
        }
      }
      return html;
    }
    const getTerritoryDropdownHtml=(area_id,user_territory_id=0,selected=0)=>{
      let html='<option value="">'+labels.get('label_select')+'</option>';
      if(user_territory_id>0){
        html='<option value="'+user_territory_id+'">'+taskData.location_territories.find(temp=>temp.id==user_territory_id)?.name+'</option>';
      }
      else{
        for(let i in taskData.location_territories){
          let location=taskData.location_territories[i];
          if(location['area_id']==area_id){
            if(location['status']=='Active') {
              html += ('<option value="' + location['id'] + '"' + (selected == location['id'] ? 'selected' : '') + ' >' + location['name'] + '</option>');
            }
          }
        }
      }
      return html;
    }
    const getDistributorDropdownHtml=(territory_id,selected=0)=>{
      let html='<option value="">'+labels.get('label_select')+'</option>';
      for(let i in taskData.distributors){
        let location=taskData.distributors[i];
        if(location['territory_id']==territory_id){
          if(location['status']=='Active') {
            html += ('<option value="' + location['id'] + '"' + (selected == location['id'] ? 'selected' : '') + ' >' + location['name'] + '</option>');
          }
        }
      }
      return html;
    }
    const getDealerDropdownHtml=(distributor_id,selected=0)=>{
      let html='<option value="">'+labels.get('label_select')+'</option>';
      for(let i in taskData.dealers){
        let location=taskData.dealers[i];
        if(location['distributor_id']==distributor_id){
          if(location['status']=='Active')
          {
            html+=('<option value="'+location['id']+'"'+(selected==location['id']?'selected':'')+' >'+location['name']+'</option>');
          }
        }
      }
      return html;
    }

    const getCropDropdownHtml=(selected=0)=>{
      let html='<option value="">'+labels.get('label_select')+'</option>';
      for(let i in taskData.crops){
        let location=taskData.crops[i];
        html+=('<option value="'+location['id']+'"'+(selected==location['id']?'selected':'')+' >'+location['name']+'</option>');
      }
      return html;
    }
    const getCropTypeDropdownHtml=(crop_id,selected=0)=>{
      let html='<option value="">'+labels.get('label_select')+'</option>';
      for(let i in taskData.crop_types){
        let location=taskData.crop_types[i];
        if(location['crop_id']==crop_id){
          if(location['status']=='Active') {
            html += ('<option value="' + location['id'] + '"' + (selected == location['id'] ? 'selected' : '') + ' >' + location['name'] + '</option>');
          }
        }
      }
      return html;
    }
    const getVarietyDropdownHtml=(crop_type_id,selected=0)=>{
      let html='<option value="">'+labels.get('label_select')+'</option>';
      for(let i in taskData.varieties){
        let location=taskData.varieties[i];
        if(location['crop_type_id']==crop_type_id){
          if(location['status']=='Active') {
            html += ('<option value="' + location['id'] + '"' + (selected == location['id'] ? 'selected' : '') + ' >' + location['name'] + '</option>');
          }
        }
      }
      return html;
    }
    const getPackSizeDropdownHtml=(variety_id,selected=0)=>{
      let html='<option value="">'+labels.get('label_select')+'</option>';
      for(let i in taskData.pack_sizes){
        let location=taskData.pack_sizes[i];
        if(location['variety_id']==variety_id){
          if(location['status']=='Active') {
            html += ('<option value="' + location['id'] + '"' + (selected == location['id'] ? 'selected' : '') + ' >' + location['name'] + '</option>');
          }
        }
      }
      return html;
    }

    const toggoleFilterPanel=async ()=>{

      $('#formDetailsSearch').toggle(400);
    }
    const initializeSearchFields=async ()=>{
      $('#dashboard_search_part_id').html(getPartDropdownHtml(taskData.user_locations.part_id,0));
      $('#dashboard_search_area_id').html(getAreaDropdownHtml(taskData.user_locations.part_id,taskData.user_locations.area_id,0));
      $('#dashboard_search_territory_id').html(getTerritoryDropdownHtml(taskData.user_locations.area_id,taskData.user_locations.territory_id,0));
      $('#dashboard_search_distributor_id').html(getDistributorDropdownHtml(taskData.user_locations.territory_id,0));
      $('#dashboard_search_dealer_id').html('<option value="">'+labels.get('label_select')+'</option>');
      $('#dashboard_search_crop_id').html(getCropDropdownHtml(0));
      $('#dashboard_search_pack_size_id').html('<option value="">'+labels.get('label_select')+'</option>');
      $('#dashboard_search_variety_id').html('<option value="">'+labels.get('label_select')+'</option>');
      $('#dashboard_search_crop_type_id').html('<option value="">'+labels.get('label_select')+'</option>');
      let html='';
      //options:new Array(globalVariables.current_fiscal_year-globalVariables.sales_starting_year+1).fill().map((temp,index) => {return {value:globalVariables.current_fiscal_year-index,label:(globalVariables.current_fiscal_year-index)+' - '+(globalVariables.current_fiscal_year-index+1)}}),
      for(let i=0;i<(globalVariables.current_fiscal_year-globalVariables.sales_starting_year+1);i++)
      {
        html += ('<option value="' + (globalVariables.current_fiscal_year-i) + '"' +' >' + (globalVariables.current_fiscal_year-i)+' - ' +(globalVariables.current_fiscal_year-i+1)+ '</option>');
      }
      $('#dashboard_search_fiscal_year').html(html);
      if ($(window).width() < 768) {
        // Code for small devices
        $('#formDetailsSearch').hide();
      }
    }
    const init=async ()=>{
      await axios.get(taskData.api_url+'/dashboard-initialize').then((res)=>{
        if (res.data.error == "") {
          taskData.location_parts=res.data.location_parts;
          taskData.location_areas=res.data.location_areas;
          taskData.location_territories=res.data.location_territories;
          taskData.distributors=res.data.distributors;
          taskData.dealers=res.data.dealers;
          taskData.user_locations=res.data.user_locations;
          taskData.crops=res.data.crops;
          taskData.crop_types=res.data.crop_types;
          taskData.varieties=res.data.varieties;
          taskData.pack_sizes=res.data.pack_sizes;
          initializeSearchFields();

        }
        else{
          toastFunctions.showResponseError(res.data)
        }
      });
    }
    const goDashboardMenu=async (dashboardTask,event)=>{
      console.log(dashboardTask)
      $('.dashboard_tab').attr('aria-selected',false)
      $(event.target).attr('aria-selected',true)
    }

    $(document).ready(function ()
    {
      $('#dashboard_menu').css("top", $('#system_top_bar').outerHeight(true))
      //console.log($('#system_top_bar').outerHeight(true))
      $(document).off("change", "#dashboard_search_part_id");
      $(document).on("change", '#dashboard_search_part_id', async function () {
        let location_id = $(this).val();
        $('#dashboard_search_dealer_id').html('<option value="">'+labels.get('label_select')+'</option>');
        $('#dashboard_search_distributor_id').html('<option value="">'+labels.get('label_select')+'</option>');
        $('#dashboard_search_territory_id').html('<option value="">'+labels.get('label_select')+'</option>');
        $('#dashboard_search_area_id').html(getAreaDropdownHtml(location_id));
      })
      $(document).off("change", "#dashboard_search_area_id");
      $(document).on("change", '#dashboard_search_area_id', async function () {
        let location_id = $(this).val();
        $('#dashboard_search_dealer_id').html('<option value="">'+labels.get('label_select')+'</option>');
        $('#dashboard_search_distributor_id').html('<option value="">'+labels.get('label_select')+'</option>');
        $('#dashboard_search_territory_id').html(getTerritoryDropdownHtml(location_id));
      })
      $(document).off("change", "#dashboard_search_territory_id");
      $(document).on("change", '#dashboard_search_territory_id', async function () {
        let location_id = $(this).val();
        $('#dashboard_search_dealer_id').html('<option value="">'+labels.get('label_select')+'</option>');
        $('#dashboard_search_distributor_id').html(getDistributorDropdownHtml(location_id));
      })
      $(document).off("change", "#dashboard_search_distributor_id");
      $(document).on("change", '#dashboard_search_distributor_id', async function () {
        let location_id = $(this).val();
        $('#dashboard_search_dealer_id').html(getDealerDropdownHtml(location_id));
      })
      $(document).off("change", "#dashboard_search_crop_id");
      $(document).on("change", '#dashboard_search_crop_id', async function () {
        let location_id = $(this).val();
        $('#dashboard_search_pack_size_id').html('<option value="">'+labels.get('label_select')+'</option>');
        $('#dashboard_search_variety_id').html('<option value="">'+labels.get('label_select')+'</option>');
        $('#dashboard_search_crop_type_id').html(getCropTypeDropdownHtml(location_id));
      })
      $(document).off("change", "#dashboard_search_crop_type_id");
      $(document).on("change", '#dashboard_search_crop_type_id', async function () {
        let location_id = $(this).val();
        $('#dashboard_search_pack_size_id').html('<option value="">'+labels.get('label_select')+'</option>');
        $('#dashboard_search_variety_id').html(getVarietyDropdownHtml(location_id));
      })
      $(document).off("change", "#dashboard_search_variety_id");
      $(document).on("change", '#dashboard_search_variety_id', async function () {
        let location_id = $(this).val();
        $('#dashboard_search_pack_size_id').html(getPackSizeDropdownHtml(location_id));
      })
    });
    if(!(globalVariables.user.id>0)){
      router.push("/login")
    }
    else{
      init();
    }

</script>
<style scoped>
.dashboard_tab{
  background:none;
  border:0;
  padding:10px 13px 11px;
  cursor:pointer;
  color:#5B6A61;
  font-weight:600;
  white-space:nowrap;
  border-bottom:3px solid transparent;
  margin-bottom:-1px;
  font-size:14.5px;
}
.dashboard_tab[aria-selected="true"]{
  color:#fff;
  background:#1F5C3A;
  border-bottom-color:#B8841A;
  border-radius:8px 8px 0 0;
  box-shadow:0 -2px 8px rgba(0,0,0,.08);
}
</style>


