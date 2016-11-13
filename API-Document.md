#All AP will be listed here!

# 1.Hospital

## 1.1 hospital_info

接口简介：根据医院hostId获得医院的信息

接口url:``~/framework/hospital/hospital_info/``

请求类型：POST/GET

接口参数：

参数|类型|默认值|是否必传|说明
----|---|------|-------|----
hostId|string||是|医院Id

返回值：

result|datum
----|----
是否成功|医院信息

## 1.2 hospital_section_list

接口简介：根据医院hostId获得医院的科室列表

接口url:``~/framework/hospital/hospital_section_list/``

请求类型：POST/GET

接口参数：

参数|类型|默认值|是否必传|说明
----|---|------|-------|----
hostId|string||是|医院Id

返回值：

result|datum
----|----
是否成功|科室列表