

## 基本信息

> 接口名称： 评估接口

> 更新时间：2020-02-27 15:03:50 

-----

## （一）获取token

### 获取接口调用凭据（access_token）接口-技术文档

### 1.接口基本信息

接口名称：获取接口调用凭据（access_token）接口

接口地址：http://localhost:8080/api/index_third?apiId=1014

### 2.接口说明

公众平台以access_token为接口调用凭据，来调用接口，所有接口的调用需要先获取access_token，access_token在15分钟内有效，过期需要重新获取，但1天内获取次数有限，开发者需自行存储

### 3.参数说明

**（1）输入参数**

说明：下列信息请联系工作人员获取

| **序号** | **参数**  | **详细描述**        |
| -------- | --------- | ------------------- |
| 1        | appid     | 申请应用的唯一appid |
| 2        | appsecret | 申请应用的appsecret |

**（2）返回参数**

说明：详细描述返回数据信息。涉及字典项或选择项的，要详细解释字典项或选择项含义。

| **序号** | **参数**     | **详细描述**         |
| -------- | ------------ | -------------------- |
| 1        | code         | 返回状态码           |
| 2        | expire       | access_token有效时间 |
| 3        | access_token | access_token值       |
| 4        | isSuccess    | 是否请求成功         |
| 5        | message      | 返回详细信息         |

**（3）返回状态**

说明：详细说明接口的返回状态，指导使用者根据反馈状态获得数据资源的各种情形。

返回代码表

| **返回代码** | **返回状态描述** |
| ------------ | ---------------- |
| **200**      | **请求成功**     |
| **301**      | **重定向**       |
| **404**      | **资源未找到**   |
| **500**      | **服务器错误**   |



## （二）获取评估结果接口

### URL

接口名称：获取接口调用凭据（access_token）接口

接口地址：http://localhost:8080/api/index_third?apiId=1017

### Headers：

| 参数名称       | 参数值           | 是否必须 | 示例 | 备注 |
| :------------- | :--------------- | :------- | :--- | :--- |
| Content-Type   | application/json | 是       |      |      |
| Accept-Charset | utf-8            | 是       |      |      |

### Query：

| 参数名称 | 是否必须 | 示例 | 备注  |
| :------- | :------- | :--- | :---- |
| token    | 是       |      | token |

### Body:

| 名称      | 类型      | 是否必须 | 默认值 | 备注 | 其他信息              |
| :-------- | :-------- | :------- | :----- | :--- | :-------------------- |
| formBeans | object [] | 非必须   |        |      | **item 类型:** object |
| QValue    | string    | 必须     |        |      |                       |
| QUnits    | string    | 必须     |        |      |                       |
| QCode     | string    | 必须     |        |      |                       |
| p_code    | string    | 非必须   |        |      |                       |
| modelIds  | string [] | 非必须   |        |      | **item 类型:** string |

#### 需要参数

| 参数名称  |       参数类型        |                   参数说明                   | 是否必须 | 示例                                  |
| :-------: | :-------------------: | :------------------------------------------: | :------: | :------------------------------------ |
| formBeans | List<ExamResultDO DO> | 由检查结果封装Bean（ExamResultDO）组成的集合 |    是    | [{ExamResultDO1},{ExamResultDO2},...] |
|  p_code   |        String         |                 人员档案编号                 |    是    | "37000000001"                         |
| modelIds  |     List<String>      |              由疾病id组成的集合              |    是    | ["0000000000004","0000000000010",...] |

#### ExamResultDO

| 参数名称 | 参数类型 | 参数说明               | 是否必须           | 示例               |
| -------- | -------- | ---------------------- | ------------------ | ------------------ |
| QValue   | String   | 检查结果               | 是（可为空字符串） | "3"/"未见明显异常" |
| QUnits   | String   | 单位                   | 是（可为空字符串） | "mmol/L"/""        |
| QCode    | String   | 检查项代码（详情下表） | 是                 | "MV_bun"/"E_XDT"   |

#### ExamResultDO可选配置项

|       检查项名称        |  检查项代码   |
| :---------------------: | :-----------: |
|        总胆红素         |    MV_ZDHS    |
|      单核细胞计数       |   MV_DHXBJS   |
|       血小板计数        |   MV_XXBJS    |
|          年龄           |     E_NL      |
|          性别           |     E_XB      |
|          身高           |     E_SG      |
|          体重           |     E_TZ      |
|         收缩压          |     E_SSY     |
|          心率           |     E_XL      |
|        血红蛋白         |    E_XHDB     |
|        甘油三酯         |    E_GYSZ     |
|       红细胞压积        |    E_HXBYJ    |
|        总胆固醇         |    E_ZDGC     |
|       红细胞计数        |    E_HXBJS    |
|      淋巴细胞计数       |   E_LBXBJS    |
|     中性粒细胞计数      |   E_ZXLXBJS   |
|       白细胞计数        |    E_BXBJS    |
|      低密度脂蛋白       |   E_DMDZDB    |
|      高密度脂蛋白       |   E_GMDZDB    |
|         血肌酐          |     E_XJG     |
|        空腹血糖         |    E_KFXT     |
|        血尿素氮         |    MV_bun     |
|         舒张压          |     E_SZY     |
| 您兄弟是否患有下列疾病? | E_NXDSFHYXLJB |
| 您姐妹是否患有下列疾病? | E_NJMSFHYXLJB |
| 您父亲是否患有下列疾病? | E_NFQSFHYXLJB |
| 您母亲是否患有下列疾病? | E_NMQSFHYXLJB |
|      您是否吸烟？       |   MV_smoke    |
|      您是否饮酒？       |    D_drink    |
|  您是否患有以下疾病？   |  E_NSFHYYXJB  |
|     平均血小板体积      |   E_PJXXBTJ   |
|      尿微量白蛋白       |   E_NWLBDB    |
|         尿蛋白          |     E_NDB     |
|       餐后2h血糖        |   E_CH2HXT    |
|        随机血糖         |    E_SJXT     |
|    糖化血红蛋白浓度     |  E_THXHDBND   |
|       谷丙转氨酶        |    E_GBZAM    |
|         血尿酸          | MV_uric_acid  |
|         心电图          |     E_XDT     |
|           B超           |     E_BC      |

## 返回数据

### 返回内容

| 名称         | 类型      | 是否必须 | 默认值 | 备注       | 其他信息              |
| :----------- | :-------- | :------- | :----- | :--------- | :-------------------- |
| pdfUrl       | string    | 非必须   |        | pdfurl     |                       |
| success      | boolean   | 非必须   |        |            |                       |
| sucessModels | object [] | 非必须   |        | 见下述表格 | **item 类型:** object |
| errorModles  | object [] | 非必须   |        | 见下述表格 | **item 类型:** object |

#### sucessModels

| 名称        | 类型   | 是否必须 | 默认值 | 备注     | 其他信息 |
| ----------- | ------ | -------- | ------ | -------- | -------- |
| model_id    | string | 必须     |        | 模型id   |          |
| r_type      | string | 必须     |        | 疾病名称 |          |
| r_p         | string | 必须     |        | p值      |          |
| r_degree    | string | 必须     |        |分级结果          |          |
| r_nl        | string | 必须     |        | 风险年龄        |          |
| r_warnp     | string | 必须     |        |年龄低风险值          |          |
| r_year      | string | 必须     |        |模型预测年限          |          |
| result_code | string | 必须     |        |高风险 中风险 低风险          |          |
| r_avgp      | string | 必须     |        |年龄平均风险          |          |

#### errorModles

| 名称         | 类型   | 是否必须 | 默认值 | 备注 | 其他信息 |
| ------------ | ------ | -------- | ------ | ---- | -------- |
| model_id     | string | 必须     |        |      |          |
| r_type       | string | 必须     |        |      |          |
| failed_cause | string | 必须     |        |      |          |

## （三）获取pdf接口

### 1.接口基本信息

接口名称：下载pdf

接口地址：http://localhost:8080/api/index_third?apiId=1019

### 2.接口说明

下载pdf

### 3.参数说明

说明：下列信息请联系工作人员获取

| **序号** | **参数** | **详细描述** |
| -------- | -------- | ------------ |
| 1        | pdfid    |              |
| 2        | token    | token        |

