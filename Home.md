# API DOCUMENT

Welcome to the MedicalApp wiki!



# 1.Hospital

## 1.0 hospital_info

接口简介：根据医院hostId获得医院的信息

URL:``~/framework/hospital/hospital_info/hostId?=``

请求类型：GET POST

请求参数：

参数|类型|默认值|是否必传|说明
----|---|------|-------|----
hostId|string|10000|是|医院hostId

result|datum
----|----
true|hospital_info