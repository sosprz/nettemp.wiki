1. Open port without TLS in docker compose 
1. Copy token from Nettemp settings
1. Turn on RULE in ESP EASY, tools > advanced
1. Set rule
1. Reboot ESPEasy


# ESP Rule
```
On System#Boot do   
  timerSet,1,60
Endon

On Rules#Timer=1 do  
      PostToHTTP, http://192.168.2.59:8000/,'Authorization: Bearer 1234567890%LF%Content-Type: application/json',`[{"rom":"espeasy1_cpu_system","value":"%sysload%","name":"esp_cpu", "group":"espeasy", "type":"system"}]`
      timerSet,1,60 
endon
```

# screenshots
![image](https://github.com/sosprz/nettemp/assets/2173677/b4361428-4976-4036-b875-155f7cdccbda)
![image](https://github.com/sosprz/nettemp/assets/2173677/883dd108-5c65-48df-8eca-1536aa2fa86c)

![image](https://github.com/sosprz/nettemp/assets/2173677/e1f4e436-2df7-445c-94b4-adac49079e7d)
![image](https://github.com/sosprz/nettemp/assets/2173677/67a32906-cd64-4221-b3be-a0015855b639)
![image](https://github.com/sosprz/nettemp/assets/2173677/211e5104-132a-4f43-b060-ee41a20715f6)


