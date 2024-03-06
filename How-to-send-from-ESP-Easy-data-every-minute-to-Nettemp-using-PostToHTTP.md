1. Open port without TLS in docker compose 
1. Copy token from Nettemp settings
1. Turn on RULE in ESP EASY, tools > advanced
1. Set rule:
```
On System#Boot do   
  timerSet,1,60
Endon

On Rules#Timer=1 do  
      PostToHTTP, http://192.168.1.7:8000/,'Authorization: Bearer 1234567890%LF%Content-Type: application/json',`[{"rom":"espeasy1_cpu_system","value":"%sysload%","name":"esp_cpu", "group":"espeasy", "type":"system"}]`
      timerSet,1,60 
endon
```