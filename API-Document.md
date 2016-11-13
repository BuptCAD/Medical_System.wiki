#All API will be listed here!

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

# 2.Section

## 1.1 section_info

接口简介：根据sectionId获得科室的信息

接口url:``~/framework/section/section_info/``

请求类型：POST/GET

接口参数：

参数|类型|默认值|是否必传|说明
----|---|------|-------|----
sectionId|string||是|科室Id

返回值：

result|datum
----|----
是否成功|医院信息

## 1.2 section_outpatient_list

接口简介：根据科室sectionId获得科室所有的门诊列表

接口url:``~/framework/section/section_outpatient_list/``

请求类型：POST/GET

接口参数：

参数|类型|默认值|是否必传|说明
----|---|------|-------|----
sectionId|string||是|科室Id

返回值：

result|datum
----|----
是否成功|门诊列表

# 3.Outpatient

## 1.1 outpatient_info

接口简介：根据outpatientId获得门诊的信息

接口url:``~/framework/outpatient/outpatient_info/``

请求类型：POST/GET

接口参数：

参数|类型|默认值|是否必传|说明
----|---|------|-------|----
outpatientId|string||是|门诊Id

返回值：

result|datum
----|----
是否成功|门诊信息

## 1.2 outpatient_doctor_list

接口简介：根据门诊outpatientId获得门诊所有的医生列表

接口url:``~/framework/outpatient/outpatient_doctor_list/``

请求类型：POST/GET

接口参数：

参数|类型|默认值|是否必传|说明
----|---|------|-------|----
outpatientId|string||是|门诊Id

返回值：

result|datum
----|----
是否成功|医生列表

## 1.3 outpatient_releasenum_list

接口简介：根据门诊outpatientId获得门诊所有的放號列表

接口url:``~/framework/outpatient/outpatient_releasenum_list/``

请求类型：POST/GET

接口参数：

参数|类型|默认值|是否必传|说明
----|---|------|-------|----
outpatientId|string||是|门诊Id
week|string||否|放號的星期

返回值：

result|datum
----|----
是否成功|放號列表


# 4.Doctor

## 1.1 doctor_info

接口简介：根据doctorId获得医生的信息

接口url:``~/framework/doctor/doctor_info/``

请求类型：POST/GET

接口参数：

参数|类型|默认值|是否必传|说明
----|---|------|-------|----
doctorId|string||是|医生Id

返回值：

result|datum
----|----
是否成功|医生信息

## 1.2 doctor_doctor_list

接口简介：根据医生doctorId获得医生所有的放号列表

接口url:``~/framework/doctor/doctor_doctor_list/``

请求类型：POST/GET

接口参数：

参数|类型|默认值|是否必传|说明
----|---|------|-------|----
doctorId|string||是|医生Id

返回值：

result|datum
----|----
是否成功|放号列表

# 5.Appointment
## 1.1 create_appointment

接口简介：創建預約

接口url:``~/framework/appointment/create_appointment/``

请求类型：POST

接口参数：

参数|类型|默认值|是否必传|说明
----|---|------|-------|----
appointment|拼接為一盒字典（jsonobject）||是|医生Id

appointment樣例：

{"id":"23829uud87-e",
"doctorid":"03b366c3-954f-42b7-8b9c-e84a39725128",
"customerid":"3bd510c6-bb78-452b-8800-e96803102c97","realseid":"4d76a781-677e-4d33-a408-9e13c2d4c0e3","idcard":"123","type":null,"sectionname":"xxx","outpatientname":"xxx","appointdate":"2016-11-13 21:20:48","cost":10.0,"telephone":"123","customername":"hhhh","doctorname":"xxx","sectionarea":"xxx"}

返回值：

result|datum
----|----
是否成功|医生信息