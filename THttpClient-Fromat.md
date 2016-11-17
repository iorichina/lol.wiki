## Struct  
<pre>thrift/XService.Client( TProtocol( TTransport( )))</pre>  
## Struct demo  
<pre>thrift/XService.Client( TBinaryProtocol( THttpClient( URI )))</pre>  
  
### Request demo  
<pre>$ curl  -H 'Accept:application/x-thrift' -H 'protocol:json' -H 'Content-Type:application/x-thrift' -d '[1,"test",1,0,{"1":{"rec":{"1":{"i64":1},"2":{"str":"hello word"},"3":{"i32":1}}}}]' 'http://127.0.0.1:8080/thrift/xservice'</pre>  
  
### Request Body format  
<pre>[
    1, //TMessageType.CALL=1
    "test", //method name of xservice
    1, //++seqid,seqid's initial value equals 0；
    0, //??
    {
        "1": { //??
            "rec": { //??
                "1": {
                    "i64": 1 //first param type & value
                },
                "2": {
                    "str": "hello word" //second param type & value
                },
                "3": {
                    "i32": 1 //third param type & value
                }
                //...
            }
        }
    }
]</pre>  
  
### Response format  
<pre>[
    1, //??seqid in Request?
    "test", //method name in Request
    2, //??TMessageType.REPLY=2
    0, //??I have no idea
    {
        "0": { //??
            "rec": { //return value struct, or out param struct??
                "1": {
                    "i32": 0 
                },
                "2": {
                    "i64": 0 
                },
                "3": { 
                    "rec": {
                        "1": {
                            "i64": 39100011
                        }
                    }
                }
            }
        }
    }
]
</pre>