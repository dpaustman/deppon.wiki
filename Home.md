


insert into auth_sys_role(gmt_create,gmt_modified,user_id,sys_role) values(now(),now(),'43c54277d69e4762bb042713f7cfa73c','ADMIN');

insert into  auth_usr_object_role(gmt_create,gmt_modified,user_id,object_type,object_id,object_env_id,role) values(now(),now(),'43c54277d69e4762bb042713f7cfa73c',"BUSINESS",11,9,"ADMIN");
insert into  auth_usr_object_role(gmt_create,gmt_modified,user_id,object_type,object_id,object_env_id,role) values(now(),now(),'43c54277d69e4762bb042713f7cfa73c',"BUSINESS",11,10,"ADMIN");


Repoman用户：43c54277d69e4762bb042713f7cfa73c 流水线定时跑任务用户：43c54277d69e4762bb042713f7cfa73c

<api>
  <version>v1.0</version>
  <uri>/cd-cloud-config/v1/{menuType}/menus/custom</uri>
  <destinations>
    <destination>
      <method>GET</method>
      <uri>/cd-cloud-config/v1/{menuType}/menus/custom</uri>
    </destination>
  </destinations>
</api>

  <api>
    <version>v1.0</version>
    <uri>/cd-cloud-config/v1/menus</uri>
    <destinations>
      <destination>
        <method>GET</method>
        <uri>/cd-cloud-config/v1/OPSMenu/menus/custom</uri>
      </destination>
    </destinations>
  </api>
  <api>
    <version>v1.0</version>
    <uri>/cd-cloud-config/v1/user/menus/favorite</uri>
    <destinations>
      <destination>
        <method>PUT</method>
        <uri>/cd-cloud-config/v1/user/favorite/menus</uri>
      </destination>
    </destinations>
  </api>
  <api>
    <version>v1.0</version>
    <uri>/cd-cloud-config/v1/user/menus/favorite/all</uri>
    <destinations>
      <destination>
        <method>GET</method>
        <uri>/cd-cloud-config/v1/user/favorite/menus</uri>
      </destination>
    </destinations>
  </api>


