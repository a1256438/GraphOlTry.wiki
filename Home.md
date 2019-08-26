Welcome to the GraphOlTry wiki!

第一步 使用docker拉資料

windows
docker pull a1256438/test:1.0
Linux
docker run a1256438/test:Linux1.0

第二步 執行
windows
docker run a1256438/test:1.0 -p 7777:80
Linux
docker run a1256438/test:Linux1.0 -p 7777:80

第三步打Api

postman設定網址 [ip]自己打
https://[ip]/graphql 

預設linux docker
https://172.17.0.2/graphql

post內容
-----------------------------------------------
    	{
 	 person(id:1){
 	 id
 	 name
 	 email
 	 }
 	 }
-----------------------------------------------
        	{
 	 persons{
 	 name
 	 }
 	 }


