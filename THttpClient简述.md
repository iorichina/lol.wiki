## 结构  
<pre>thrift/XService.Client( TProtocol( TTransport( )))</pre>  
## 示例  
<pre>thrift/XService.Client( TBinaryProtocol( THttpClient( URI )))</pre>  
  
### 请求示例  
<pre>$ curl  -H 'Accept:application/x-thrift' -H 'protocol:json' -H 'Content-Type:application/x-thrift' -d '[1,"test",1,0,{"1":{"rec":{"1":{"i64":1},"2":{"str":"hello word"},"3":{"i32":1}}}}]' 'http://127.0.0.1:8080/thrift/xservice'</pre>  
  
### 请求体解析  
<pre>[
    1, //TMessageType.CALL=1
    "test", //xservice的方法名
    1, //++seqid,seqid初始0，代码中每调用一次XService的方法，都先自增；
    0, //?
    {
        "1": { //?
            "rec": { //?
                "1": {
                    "i64": 1 //第一个参数类型及值
                },
                "2": {
                    "str": "hello word" //第二个参数类型及值
                },
                "3": {
                    "i32": 1 //第三个参数类型及值
                }
                //...
            }
        }
    }
]</pre>  
  
### 响应体解析  
<pre>[
    1, //？请求的seqid
    "test", //请求的service的方法名
    2, //？TMessageType.REPLY=2
    0, //？
    {
        "0": { //？
            "rec": { //？返回值结构体
                "1": {
                    "i32": 0 //？返回值结构体值1
                },
                "2": {
                    "i64": 0 //？返回值结构体值2
                },
                "3": { //？返回值结构体值3
                    "rec": {
                        "1": {
                            "i64": 39100011
                        },
                        "2": {
                            "i32": 0
                        },
                        "3": {
                            "i32": 3
                        },
                        "4": {
                            "i32": 1463975192
                        },
                        "5": {
                            "i32": 1471751192
                        }
                    }
                }
            }
        }
    }
]
</pre>