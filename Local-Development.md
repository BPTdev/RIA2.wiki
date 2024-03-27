# Introduction

The project needs some servers so here's a short list about those. You'll find all the usefull information:

## Run the development environement

### Api Gateway  
It's the server responsible for the api gateway, it's handling communication between all services  
Port : `5170`  
Directory : `/APIGateway`  
Start : `php artisan serve --port=5170`   

### Label Server  
It's the server responsible for handling the requests and responses to the different labels detection components  
Port : `5171`   
Directory : `/LabelDetection`  
Start : `python3 LabelServer.py`  

### Frontend  
It's the server responsible for the frontend in react  
Port : `5173`  
Directory : `/Ui/frontend`
Start : `npm start`

## Build assets for development

### Tailwindcss  
It's the server responsible to build the style  
Port : `null`   
Directory : `/Ui/frontend`  
Start : `npm run tailwind`  

