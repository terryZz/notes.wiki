*API of platform-web* _2015/11/04 17:51:20_


#### **0. 导出权利要求说明书** ####
- **URL:** */agent/patent/download/rightdescribe/{patentId}*
- **Request:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| patentId | String | patentId | Y |
- **Response:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| code | int | 状态码 | Y |
| msg | String | 状态码说明信息 | N |
| data | ? | 返回数据 | N |

- - - - - - - - - - - - - - - -

#### **1. 我服务的专利信息--统计** ####
- **URL:** */agent/patent/statistics/{userId}*
- **Request:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| userId | String | userId | Y |
- **Response:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| code | int | 状态码 | Y |
| msg | String | 状态码说明信息 | N |
| data | ? | 返回数据 | N |

- - - - - - - - - - - - - - - -

#### **2. 我服务的专利状态统计信息--统计** ####
- **URL:** */agent/patent/stauts/statistics*
- **Request:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|

- **Response:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| code | int | 状态码 | Y |
| msg | String | 状态码说明信息 | N |
| data | ? | 返回数据 | N |

- - - - - - - - - - - - - - - -

#### **3. 我的专利详情 (专利的简介 和 委任信息)** ####
- **URL:** */agent/patent/details*
- **Request:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| patentId | Long | patentId | Y |
- **Response:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| code | int | 状态码 | Y |
| msg | String | 状态码说明信息 | N |
| data | ? | 返回数据 | N |

- - - - - - - - - - - - - - - -

#### **4. 我的专利 (状态流水信息)** ####
- **URL:** */agent/patent/status/list*
- **Request:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| patentId | Long | patentId | Y |
- **Response:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| code | int | 状态码 | Y |
| msg | String | 状态码说明信息 | N |
| data | ? | 返回数据 | N |

- - - - - - - - - - - - - - - -

#### **5. 我的专利说明书** ####
- **URL:** */agent/patent/application*
- **Request:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| patentId | Long | patentId | Y |
- **Response:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| code | int | 状态码 | Y |
| msg | String | 状态码说明信息 | N |
| data | ? | 返回数据 | N |

- - - - - - - - - - - - - - - -

#### **6. 提交技术查新信息** ####
- **URL:** */agent/patent/priorart*
- **Request:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| patentId | Long | patentId | Y || describe | String | describe | Y || conclusion | Integer | conclusion | Y || feature | String | feature | Y || files | MultipartFile[] | files | Y |
- **Response:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| code | int | 状态码 | Y |
| msg | String | 状态码说明信息 | N |
| data | ? | 返回数据 | N |

- - - - - - - - - - - - - - - -

#### **7. 获取专利的技术查新信息** ####
- **URL:** */agent/patent/priorart/info*
- **Request:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| patentId | Long | patentId | Y |
- **Response:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| code | int | 状态码 | Y |
| msg | String | 状态码说明信息 | N |
| data | ? | 返回数据 | N |

- - - - - - - - - - - - - - - -

#### **8. 我的专利说明书编辑** ####
- **URL:** */agent/patent/application/edit*
- **Request:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| files | MultipartFile[] | files | Y || id | Long | ID | Y |
| userId | Long | 操作的用户id | Y |
| patentId | Long | 专利id | Y |
| caseId | String | 案号 | Y |
| inventName | String | 发明名称 | Y |
| patentName | String | 专利名称 | Y |
| technologyField | String | 技术领域 | Y |
| backgroundTechnology | String | 背景技术 | Y |
| inventContent | String | 发明内容 | Y |
| implementWay | String | 具体实施方式 | Y |
| pictureDescribe | String | 附图及说明 | Y |
| pictureUrls | List | 附件URL | Y |
| patentRights | List | 权利要求 | Y |
| summary | String | 摘要 | Y |
| editDate | Date | 编辑时间 | Y |

- **Response:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| code | int | 状态码 | Y |
| msg | String | 状态码说明信息 | N |
| data | ? | 返回数据 | N |

- - - - - - - - - - - - - - - -

#### **9. 导出说明书** ####
- **URL:** */agent/patent/download/specification*
- **Request:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| patentId | Long | patentId | Y |
- **Response:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| code | int | 状态码 | Y |
| msg | String | 状态码说明信息 | N |
| data | ? | 返回数据 | N |

- - - - - - - - - - - - - - - -

#### **10. 获取委托绘图信息** ####
- **URL:** */agent/patent/drawinfo*
- **Request:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| patentId | Long | patentId | Y |
- **Response:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| code | int | 状态码 | Y |
| msg | String | 状态码说明信息 | N |
| data | ? | 返回数据 | N |

- - - - - - - - - - - - - - - -

#### **11. 委托绘图** ####
- **URL:** */agent/patent/req/draw*
- **Request:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| patentId | String | patentId | Y || timeLimit | String | timeLimit | Y || msg | String | msg | Y || files | String | files | Y || relateFiles | MultipartFile[] | relateFiles | Y |
- **Response:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| code | int | 状态码 | Y |
| msg | String | 状态码说明信息 | N |
| data | ? | 返回数据 | N |

- - - - - - - - - - - - - - - -

#### **12. 提交图档** ####
- **URL:** */agent/patent/req/draw/file*
- **Request:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| patentId | String | patentId | Y || userId | String | userId | Y || msg | String | msg | Y || files | MultipartFile[] | files | Y || relateFiles | List | relateFiles | Y |
- **Response:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| code | int | 状态码 | Y |
| msg | String | 状态码说明信息 | N |
| data | ? | 返回数据 | N |

- - - - - - - - - - - - - - - -

#### **13. 绘图确认** ####
- **URL:** */agent/patent/req/draw/sure*
- **Request:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| patentId | String | patentId | Y || userId | String | userId | Y |
- **Response:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| code | int | 状态码 | Y |
| msg | String | 状态码说明信息 | N |
| data | ? | 返回数据 | N |

- - - - - - - - - - - - - - - -

#### **14. 绘图退回** ####
- **URL:** */agent/patent/req/draw/reject*
- **Request:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| patentId | String | patentId | Y || userId | String | userId | Y |
- **Response:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| code | int | 状态码 | Y |
| msg | String | 状态码说明信息 | N |
| data | ? | 返回数据 | N |

- - - - - - - - - - - - - - - -

#### **15. 获取委托绘图的流程状态信息** ####
- **URL:** */agent/patent/draw/status/list*
- **Request:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| patentId | String | patentId | Y |
- **Response:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| code | int | 状态码 | Y |
| msg | String | 状态码说明信息 | N |
| data | ? | 返回数据 | N |

- - - - - - - - - - - - - - - -

#### **16. 我的专利列表** ####
- **URL:** */agent/patent/list*
- **Request:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| userId | String | userId | Y || patentStaus | Integer | patentStaus | Y |
- **Response:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| code | int | 状态码 | Y |
| msg | String | 状态码说明信息 | N |
| data | ? | 返回数据 | N |

- - - - - - - - - - - - - - - -

#### **17. 获取委托人信息** ####
- **URL:** */agent/patent/consignor*
- **Request:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| patentId | Long | patentId | Y |
- **Response:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| code | int | 状态码 | Y |
| msg | String | 状态码说明信息 | N |
| data | ? | 返回数据 | N |

- - - - - - - - - - - - - - - -

#### **18. 删除单个附件** ####
- **URL:** */attachment/delete*
- **Request:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| patentId | Long | 附件相关的专利ID,可为null | Y || id | Long | 附件的ID | Y |
- **Response:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| code | int | 状态码 | Y |
| msg | String | 状态码说明信息 | N |
| data | ? | 返回数据 | N |

- - - - - - - - - - - - - - - -

#### **19. 买家购买简明型服务** ####
- **URL:** */patent/basicform/submit*
- **Request:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| id | Long | 数据库物理 ID | Y |
| patentId | Long | 对应的专利 ID | Y |
| attachments | List | 交底书相关的所有附件 ID | Y |
| type |  [Patent.Type](#Patent.Type)  | 专利类型 | Y |
| technosphere |  [Patent.Technosphere](#Patent.Technosphere)  | 专利领域 | Y |
| subject | String | 主题或名称 | Y |
| keywords | List | 关键词 | Y |
| bugs | String | 缺陷不足 | Y |
| description | String | 专利详细描述 | Y |
| advantage | String | 专利优势或带来的有益效果 | Y |

- **Response:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| code | int | 状态码 | Y |
| msg | String | 状态码说明信息 | N |
| data | ? | 返回数据 | N |

- - - - - - - - - - - - - - - -

#### **20. 编辑更新技术交底书** ####
- **URL:** */patent/basicform/update*
- **Request:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| id | Long | 数据库物理 ID | Y |
| patentId | Long | 对应的专利 ID | Y |
| attachments | List | 交底书相关的所有附件 ID | Y |
| type |  [Patent.Type](#Patent.Type)  | 专利类型 | Y |
| technosphere |  [Patent.Technosphere](#Patent.Technosphere)  | 专利领域 | Y |
| subject | String | 主题或名称 | Y |
| keywords | List | 关键词 | Y |
| bugs | String | 缺陷不足 | Y |
| description | String | 专利详细描述 | Y |
| advantage | String | 专利优势或带来的有益效果 | Y |

- **Response:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| code | int | 状态码 | Y |
| msg | String | 状态码说明信息 | N |
| data | ? | 返回数据 | N |

- - - - - - - - - - - - - - - -

#### **21. 查看技术交底书** ####
- **URL:** */patent/basicform/view*
- **Request:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| patentId | Long | 专利ID | Y |
- **Response:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| code | int | 状态码 | Y |
| msg | String | 状态码说明信息 | N |
| data | ? | 返回数据 | N |

- - - - - - - - - - - - - - - -

#### **22. 添加一个专利相关人员(技术联络人/发明人/申请人)** ####
- **URL:** */supporter/add*
- **Request:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| id | Long |  | Y |
| userId | Long |  | Y |
| nation | String |  | Y |
| applicantType |  [Supporter.ApplicantType](#Supporter.ApplicantType)  |  | Y |
| name | String |  | Y |
| idcard | String |  | Y |
| province | String |  | Y |
| city | String |  | Y |
| district | String |  | Y |
| address | String |  | Y |
| zipcode | String |  | Y |
| telephone | String |  | Y |
| type |  [Supporter.Type](#Supporter.Type)  |  | Y |

- **Response:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| code | int | 状态码 | Y |
| msg | String | 状态码说明信息 | N |
| data | ? | 返回数据 | N |

- - - - - - - - - - - - - - - -

#### **23. 更新专利相关人员(技术联络人/发明人/申请人)** ####
- **URL:** */supporter/update*
- **Request:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| id | Long |  | Y |
| userId | Long |  | Y |
| nation | String |  | Y |
| applicantType |  [Supporter.ApplicantType](#Supporter.ApplicantType)  |  | Y |
| name | String |  | Y |
| idcard | String |  | Y |
| province | String |  | Y |
| city | String |  | Y |
| district | String |  | Y |
| address | String |  | Y |
| zipcode | String |  | Y |
| telephone | String |  | Y |
| type |  [Supporter.Type](#Supporter.Type)  |  | Y |

- **Response:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| code | int | 状态码 | Y |
| msg | String | 状态码说明信息 | N |
| data | ? | 返回数据 | N |

- - - - - - - - - - - - - - - -

#### **24. 删除专利相关人员(技术联络人/发明人/申请人)** ####
- **URL:** */supporter/delete*
- **Request:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| id | Long | 人员ID | Y || token | String | token | Y |
- **Response:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| code | int | 状态码 | Y |
| msg | String | 状态码说明信息 | N |
| data | ? | 返回数据 | N |

- - - - - - - - - - - - - - - -

#### **25. 获取邀请的成员信息** ####
- **URL:** */user/getMembers*
- **Request:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|

- **Response:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| code | int | 状态码 | Y |
| msg | String | 状态码说明信息 | N |
| data | ? | 返回数据 | N |

- - - - - - - - - - - - - - - -

#### **26. 获取用户信息** ####
- **URL:** */user/getUserInfo*
- **Request:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|

- **Response:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| code | int | 状态码 | Y |
| msg | String | 状态码说明信息 | N |
| data | ? | 返回数据 | N |

- - - - - - - - - - - - - - - -

#### **27. freelancer获取自己的待认证认证信息** ####
- **URL:** */user/getAgentAuthInfo*
- **Request:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|

- **Response:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| code | int | 状态码 | Y |
| msg | String | 状态码说明信息 | N |
| data | ? | 返回数据 | N |

- - - - - - - - - - - - - - - -

#### **28. 绑定邮箱** ####
- **URL:** */user/setEmail*
- **Request:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| email | String | 邮箱 | Y || authCode | String | 邮箱验证码 | Y |
- **Response:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| code | int | 状态码 | Y |
| msg | String | 状态码说明信息 | N |
| data | ? | 返回数据 | N |

- - - - - - - - - - - - - - - -

#### **29. 非个人用户注册** ####
- **URL:** */user/imPersonalRegister*
- **Request:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| companyName | String | 公司名称 | Y || industry | String | 所属行业 | Y || credential | String | 用户名（手机号码or有邮箱） | Y || authCode | String | 验证码 | Y || pwdHash | String | 密码 | Y |
- **Response:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| code | int | 状态码 | Y |
| msg | String | 状态码说明信息 | N |
| data | ? | 返回数据 | N |

- - - - - - - - - - - - - - - -

#### **30. freelancer提交自己的认证信息** ####
- **URL:** */user/submitAgentCertInfo*
- **Request:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| agent | Long | 认证主体信息（证书和工作经历除外） | Y || id | Long |  | Y |
| userId | Long |  | Y |
| nickname | String |  | Y |
| name | String |  | Y |
| idcard | String |  | Y |
| idcardImage0 | String |  | Y |
| idcardImage1 | String |  | Y |
| gender | Integer |  | Y |
| birthday | Date |  | Y |
| province | String |  | Y |
| city | String |  | Y |
| district | String |  | Y |
| address | String |  | Y |
| degree | String |  | Y |
| graduatedFrom | String |  | Y |
| major | String |  | Y |
| qq | String |  | Y |
| wroteYears | Integer |  | Y |
| wrotePatentNum | Integer |  | Y |
| goodAt0 | String |  | Y |
| goodAt1 | String |  | Y |
| title | String |  | Y |
| serviceDays | byte |  | Y |
| serviceHours | int |  | Y |
| exceptDays | String |  | Y |
| outOfService | boolean |  | Y |
| emergencyService | boolean |  | Y |
| authComment | String |  | Y |
| authUserId | Long |  | Y |
| authDate | Date |  | Y |
| state |  [Agent.State](#Agent.State)  |  | Y |
| agentCertificates | List |  | Y |
| agentWorkHistories | List |  | Y |
| startDates | String[] | 工作经历-开始时间 | Y || endDates | Date[] | 工作经历-结束时间 | Y || workContents | Date[] | 工作经历-工作内容简介 | Y |
- **Response:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| code | int | 状态码 | Y |
| msg | String | 状态码说明信息 | N |
| data | ? | 返回数据 | N |

- - - - - - - - - - - - - - - -

#### **31. 平台获取下一个待认证卖家信息** ####
- **URL:** */user/getNextSellerTodoAuth*
- **Request:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|

- **Response:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| code | int | 状态码 | Y |
| msg | String | 状态码说明信息 | N |
| data | ? | 返回数据 | N |

- - - - - - - - - - - - - - - -

#### **32. 发送验证码** ####
- **URL:** */user/sendIdentifyCode*
- **Request:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| credential | String | 用户名(邮箱or手机号码) | Y |
- **Response:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| code | int | 状态码 | Y |
| msg | String | 状态码说明信息 | N |
| data | ? | 返回数据 | N |

- - - - - - - - - - - - - - - -

#### **33. 个人注册（freelancer和个人买家）** ####
- **URL:** */user/personalRegister*
- **Request:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| credential | String | 用户名（手机号码or邮箱） | Y || pwdHash | String | 密码 | Y || authCode | String | 验证码 | Y || roleId | int | 角色类型（1：买家，4：freelancer） | Y |
- **Response:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| code | int | 状态码 | Y |
| msg | String | 状态码说明信息 | N |
| data | ? | 返回数据 | N |

- - - - - - - - - - - - - - - -

#### **34. 登录** ####
- **URL:** */user/login*
- **Request:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| credential | String | 用户名 | Y || pwdHash | String | 密码 | Y |
- **Response:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| code | int | 状态码 | Y |
| msg | String | 状态码说明信息 | N |
| data | ? | 返回数据 | N |

- - - - - - - - - - - - - - - -

#### **35. TODO 注销** ####
- **URL:** */user/logout*
- **Request:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| token | String | 放在param中 | Y |
- **Response:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| code | int | 状态码 | Y |
| msg | String | 状态码说明信息 | N |
| data | ? | 返回数据 | N |

- - - - - - - - - - - - - - - -

#### **36. 保存企业用户和个人用户的基本信息--头像Url和昵称** ####
- **URL:** */user/updateBaseInfo*
- **Request:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| avatarUrl | String | avatarUrl头像url | Y || nickname | String | nickName昵称非空 | Y |
- **Response:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| code | int | 状态码 | Y |
| msg | String | 状态码说明信息 | N |
| data | ? | 返回数据 | N |

- - - - - - - - - - - - - - - -

#### **37. 修改企业用户的主体信息** ####
- **URL:** */user/updateMainInfo*
- **Request:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| logoUrl | String | logo地址 | Y || companyName | String | 公司名称 | Y || industry | String | 行业 | Y || license | String | 营业执照 | Y || province | String | 省 | Y || city | String | 市 | Y || district | String | 区 | Y || address | String | 详细地址 | Y || telphone | String | 座机号码 | Y |
- **Response:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| code | int | 状态码 | Y |
| msg | String | 状态码说明信息 | N |
| data | ? | 返回数据 | N |

- - - - - - - - - - - - - - - -

#### **38. 邀请成员** ####
- **URL:** */user/inviteMembers*
- **Request:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| realNames | String[] | 被邀请人的真实姓名 | Y || emails | String[] | 被邀请人的邮件（可多个） | Y || roles | int[] | 被邀请人的角色（2:普通成员，3:管理员，可多个） | Y || msg | String | 邀请信息 | Y |
- **Response:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| code | int | 状态码 | Y |
| msg | String | 状态码说明信息 | N |
| data | ? | 返回数据 | N |

- - - - - - - - - - - - - - - -

#### **39. 删除成员** ####
- **URL:** */user/deleteMember*
- **Request:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| deleteTargetUserId | Long | 待删除用户的userId | Y |
- **Response:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| code | int | 状态码 | Y |
| msg | String | 状态码说明信息 | N |
| data | ? | 返回数据 | N |

- - - - - - - - - - - - - - - -

#### **40. 修改成员角色信息** ####
- **URL:** */user/updateMemberRole*
- **Request:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| targetUserId | Long | 要修改的用户userId | Y || originalRoleId | int | 修改前角色值（2/3） | Y || targetRoleId | int | 修改后的角色值（2/3） | Y |
- **Response:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| code | int | 状态码 | Y |
| msg | String | 状态码说明信息 | N |
| data | ? | 返回数据 | N |

- - - - - - - - - - - - - - - -

#### **41. 平台获取卖家信息输入：注册时间（最近7天，最近3个月）、选择起止时间、关键字输出：所有卖家，待认证卖家，已认证卖家隐含规格：分页** ####
- **URL:** */user/getSellers*
- **Request:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| startDate | Date |  | Y |
| endDate | Date |  | Y |
| keyWords | String |  | Y |
| pageNo | int |  | Y |
| pageNum | int |  | Y |
| role | int |  | Y |

- **Response:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| code | int | 状态码 | Y |
| msg | String | 状态码说明信息 | N |
| data | ? | 返回数据 | N |

- - - - - - - - - - - - - - - -

#### **42. 平台对卖家进行信息认证** ####
- **URL:** */user/submitAuth*
- **Request:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| agentId | Long |  | Y |
| userId | Long |  | Y |
| pass | boolean |  | Y |
| authUserId | Long |  | Y |
| authComment | String |  | Y |
| authDate | Date |  | Y |
| state |  [Agent.State](#Agent.State)  |  | Y |

- **Response:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| code | int | 状态码 | Y |
| msg | String | 状态码说明信息 | N |
| data | ? | 返回数据 | N |

- - - - - - - - - - - - - - - -

#### **43. 查找用户的平台顾问** ####
- **URL:** */user/counselor*
- **Request:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|

- **Response:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| code | int | 状态码 | Y |
| msg | String | 状态码说明信息 | N |
| data | ? | 返回数据 | N |

- - - - - - - - - - - - - - - -

#### **44. 获取买家信息（个人买家1，公司买家-普通成员2，公司买家-管理员3）** ####
- **URL:** */user/getBuyers*
- **Request:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| startDate | Date |  | Y |
| endDate | Date |  | Y |
| keyWords | String |  | Y |
| pageNo | int |  | Y |
| pageNum | int |  | Y |
| role | int |  | Y |

- **Response:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| code | int | 状态码 | Y |
| msg | String | 状态码说明信息 | N |
| data | ? | 返回数据 | N |

- - - - - - - - - - - - - - - -

#### **45. 修改登录密码** ####
- **URL:** */user/changeLoginPwd*
- **Request:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| oldPwd | String | 旧登录密码 | Y || newPwd | String | 新登录密码 | Y |
- **Response:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| code | int | 状态码 | Y |
| msg | String | 状态码说明信息 | N |
| data | ? | 返回数据 | N |

- - - - - - - - - - - - - - - -

#### **46. 设置安全密码** ####
- **URL:** */user/setSecurePwd*
- **Request:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| credential | String | 用户名 | Y || authCode | String | authCode | Y || securePwd | String | securePwd | Y |
- **Response:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| code | int | 状态码 | Y |
| msg | String | 状态码说明信息 | N |
| data | ? | 返回数据 | N |

- - - - - - - - - - - - - - - -

#### **47. 修改安全密码** ####
- **URL:** */user/changeSecurePwd*
- **Request:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| oldPwd | String | 旧安全密码 | Y || newPwd | String | 新安全密码 | Y |
- **Response:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| code | int | 状态码 | Y |
| msg | String | 状态码说明信息 | N |
| data | ? | 返回数据 | N |

- - - - - - - - - - - - - - - -

#### **48. 设置支付密码** ####
- **URL:** */user/setPayPwd*
- **Request:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| authCode | String | authCode | Y || payPwd | String | payPwd | Y |
- **Response:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| code | int | 状态码 | Y |
| msg | String | 状态码说明信息 | N |
| data | ? | 返回数据 | N |

- - - - - - - - - - - - - - - -

#### **49. 修改支付密码** ####
- **URL:** */user/changePayPwd*
- **Request:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| oldPwd | String | 旧支付密码 | Y || newPwd | String | 新支付密码 | Y |
- **Response:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| code | int | 状态码 | Y |
| msg | String | 状态码说明信息 | N |
| data | ? | 返回数据 | N |

- - - - - - - - - - - - - - - -

#### **50. 绑定手机** ####
- **URL:** */user/setMobile*
- **Request:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| mobile | String | 手机号码 | Y || authCode | String | authCode | Y |
- **Response:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| code | int | 状态码 | Y |
| msg | String | 状态码说明信息 | N |
| data | ? | 返回数据 | N |

- - - - - - - - - - - - - - - -

#### **51. 修改手机** ####
- **URL:** */user/changeMobile*
- **Request:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| mobile | String | 手机号码 | Y || authCode | String | 手机验证码 | Y |
- **Response:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| code | int | 状态码 | Y |
| msg | String | 状态码说明信息 | N |
| data | ? | 返回数据 | N |

- - - - - - - - - - - - - - - -

#### **52. 修改邮箱** ####
- **URL:** */user/changeEmail*
- **Request:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| email | String | 邮箱 | Y || authCode | String | authCode | Y |
- **Response:**

| Name | Type | Description | Required |
|:---:|:---:|:---:|:---:|
| code | int | 状态码 | Y |
| msg | String | 状态码说明信息 | N |
| data | ? | 返回数据 | N |

- - - - - - - - - - - - - - - -


 -------------- 



 -------------- 



 -------------- 

#### **Appendices:** ####

<span id='Supporter.ApplicantType'>Supporter.ApplicantType</span>

| Enum | Description |
| :--: | :--: |
| PERSONAL | - |
| COMPANY | - |
| COLLEGE | - |
| RND_INSTITUTION | - |
| PUB_INSTITUTION | - |

 ------------- 
<span id='Patent.Type'>Patent.Type</span>

| Enum | Description |
| :--: | :--: |
| INVETION | - |
| UTILITY_MODEL | - |
| DESIGN | - |
| MIX | - |

 ------------- 
<span id='Agent.State'>Agent.State</span>

| Enum | Description |
| :--: | :--: |
| STAT_NEW | - |
| STAT_SUBMIT | - |
| STAT_NORMAL | - |
| STAT_FAIL | - |
| STAT_STOP_DELIVER | - |
| STAT_END | - |

 ------------- 
<span id='Patent.Technosphere'>Patent.Technosphere</span>

| Enum | Description |
| :--: | :--: |
| MECHANICAL | - |
| ELECTRICAL | - |
| MATERIAL | - |
| TELECOMMUNICATION | - |
| MEDICAL_DEVICE | - |
| SOFTWARE | - |
| OTHER | - |

 ------------- 
<span id='Supporter.Type'>Supporter.Type</span>

| Enum | Description |
| :--: | :--: |
| APPLICANT | - |
| INVENTOR | - |
| CONTACTER | - |

 ------------- 
