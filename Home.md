**Document**

>>>
Transfer Arris Data To ShopFloor DB

Using the HTTP protocol to Invok SFIS Web API service
    
Developer：David1_Su@pegatroncorp.com #32163

Dev History：

*  v1.0.0 online 2018/06/13

* .....

*  v1.0.29 2019

- [x] C# Example

- [x] javascript Example

- [x] Java Example
>>>

**SFIS GetUnitInfo Web API URL：**
>  http://172.18.202.12:80/QSite_SFIS/QApi/TspQApi-Arris-GetUnitInfo
  
**Input Parameter Description(Case Sensitive)：**

> | Name | Type | param Example | param Description | 
> | :----| :--: | :------------ | :---------------- |
> | mbID    | string   | 19XXN6XB146V0015  | Motherboard ID |
> | device  | string   | 635081            | Device ID |

>  ```
Input JSON Format
{
  "mbID": "19XXN6XB146V0015",
  "device": "635081"
}
>  ```

**Output Parameter Description(Case Sensitive)：**

> | Name | Type | param Example | param Description | 
> | :----| :--: | :------------ | :---------------- |
> | _returnCode    | string   | 1       | Return Code    |
> | _returnMessage | string   | success | Return Message |

>  Error Code List：

>  *  _returnCode=1  >> successful

>  *  _returnCode=-1 >> no sn parameters input

>  *  _returnCode=-2 >> connection fail(please check loacl log)

>  *  _returnCode=-3 >> SN no data

>  *  _returnCode=-4 >> data transfer sp fail

>  *  _returnCode=-5 >> Not expected Error


>  ```
Output JSON Format
{
  "_returnCode": 1,
  "_returnMessage": "success"
}
>  ```

**HTTP GET Example：**

>  http://172.22.89.72:80/QSite_SFIS/QApi/TspQApi-Arris-GetUnitInfo?mbID=19XXN6XB146V0015&device=635081

**HTTP POST Example：**

>  ```
curl -X POST \
    http://172.18.202.12:80/QSite_SFIS/QApi/TspQApi-Arris-GetUnitInfo \
    -H 'Accept: application/json' \
    -H 'Content-Type: application/json' \
    -d '{
    "mbID": "19XXN6XB146V0015",
    "device": "635081"
  }'
```

>  ```
javascript
  var settings = {
    "async": true,
    "crossDomain": true,
    "url": "http://172.18.202.12:80/QSite_SFIS/QApi/TspQApi-Arris-GetUnitInfo",
    "method": "POST",
    "headers": {
      "Accept": "application/json",
      "Content-Type": "application/json",
    },
    "processData": false,
    "data": "{\n  \"mbID\": \"19XXN6XB146V0015\",\n  \"device\": \"635081\"\n}"
  }
  $.ajax(settings).done(function (response) {
    console.log(response);
  });
```

>  ```
Java
  OkHttpClient client = new OkHttpClient();  
  MediaType mediaType = MediaType.parse("application/json");
  RequestBody body = RequestBody.create(mediaType, "{\n  \"mbID\": \"19XXN6XB146V0015\",\n  \"device\": \"635081\"\n}");
  Request request = new Request.Builder()
    .url("http://172.18.202.12:80/QSite_SFIS/QApi/TspQApi-Arris-GetUnitInfo")
    .post(body)
    .addHeader("Accept", "application/json")
    .addHeader("Content-Type", "application/json")
    .build();  
  Response response = client.newCall(request).execute();
```

>  ```
C#
  var client = new RestClient("http://172.18.202.12:80/QSite_SFIS/QApi/TspQApi-Arris-GetUnitInfo");
  var request = new RestRequest(Method.POST);
  request.AddHeader("Content-Type", "application/json");
  request.AddHeader("Accept", "application/json");
  request.AddParameter("undefined", "{\n  \"mbID\": \"19XXN6XB146V0015\",\n  \"device\": \"635081\"\n}", ParameterType.RequestBody);
  IRestResponse response = client.Execute(request);
```

>>>
Configuration:
 * "arris_DB": "SZASCD0",
 * "arris_DB_TEST": "SZASCD0QA",
 * "arris_sqlServer_Castle01_connStr_test": "w86+87FZgzUc7ULHqtuNBWZT0ZG1x/Q5pmqlExYEra0YIVLFF19Rbj61BO5uLydJuLQNjBcsywQ2fFBaXwdhI4ETHtonseOwQ2Rqed7NkHcnkenFcHUOCQ==",
 * "arris_sqlServer_Castle01_connStr": "w86+87FZgzUc7ULHqtuNBWZT0ZG1x/Q5pmqlExYEra0YIVLFF19Rbj61BO5uLydJuLQNjBcsywSdg8NVaNXe0F/FNiZ63a69Go+DIAJV597Aw0AeFHEYoA==",
 * "arris_sqlServer_Castle01_IP_Test": "172.18.202.33",
 * "arris_sqlServer_Castle01_IP": "172.23.85.28",

>>>

**Work flow：**
>  ```mermaid
graph TD;
  Start -. 用ISN前兩碼當條件查詢存在於Arris的那一個Table裡 .-> TP.TOOL_CHK_ARRIS_TRANS;
  TP.TOOL_CHK_ARRIS_TRANS -. Get Arris MS-SQL Connection String .-> 讀取Config檔取得連線字串;
  讀取Config檔取得連線字串 -. 呼叫 Arris SQL-Server Procedure .-> usp_EMS_JSON_GetUnitInfo;
  usp_EMS_JSON_GetUnitInfo -. Transfer Arris Data To SFIS DB .-> TP.TOOL_ARRIS_TRANSFER;
  TP.TOOL_ARRIS_TRANSFER-. Return result message .-> End;