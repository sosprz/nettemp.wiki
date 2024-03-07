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
# screenshots
![image](https://github.com/sosprz/nettemp/assets/2173677/165bce19-6707-4bc3-ba5b-185dce93db6e)
![image](https://github.com/sosprz/nettemp/assets/2173677/b4361428-4976-4036-b875-155f7cdccbda)
![image](https://github.com/sosprz/nettemp/assets/2173677/4ccf8c6e-7958-4bad-a03a-8f45c263fd8b)

