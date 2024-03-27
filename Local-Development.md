# Introduction

The project needs some servers so here's a short list about those. You'll find all the usefull information:

## Run the development environement

### Api Gateway  
It's a flask server responsible for the api gateway, it's handling communication between all services  
Port : `5170`  
Directory : `/APIGateway`  
Start : `python3 APIGatewayServer.py`   

### Label Server  
It's a flask server responsible for handling the requests and responses to the different labels detection components  
Port : `5171`   
Directory : `/LabelDetection`  
Start : `python3 LabelServer.py`  

### Frontend  
It's a docker container responsible for the frontend in react  
Port : `5173`  
Directory : `/Ui/frontend`
Build : `docker build -t react-app .`
Start : `docker run -p 5173:5173 react-app`

## Build assets for development

### Tailwindcss  
It's the server responsible to build the style  
Port : `null`   
Directory : `/Ui/frontend`  
Start : `npm run tailwind`  
