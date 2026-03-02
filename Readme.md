# DevOps Assignment 1 - AWS API Gateway (Manual Setup)

##  Overview
This project demonstrates manual configuration of an AWS REST API Gateway with three routes integrated with external public APIs.

Stage Name: `v1`


## 🏗 Architecture

Client → AWS API Gateway → External Public APIs

- /json/{todo} → jsonplaceholder.typicode.com/{todo}  
- /weather → api.open-meteo.com/v1/forecast (requires latitude, longitude; optional hourly)  
- /countries/{name} → restcountries.com/v3.1/name/{name}

---

##  Base Invoke URL

https://7jkbzrjv67.execute-api.ap-south-1.amazonaws.com/v1


## 🔹 Route 1: /json/{todo}

### Description
Full path proxy integration with:
https://jsonplaceholder.typicode.com/{todo}

### Example curl

```bash
curl "https://7jkbzrjv67.execute-api.ap-south-1.amazonaws.com/v1/json/todos"
```



---

## 🔹 Route 2: /weather

### Description
Query parameter integration with:
https://api.open-meteo.com/v1/forecast


Required query parameters:
- latitude
- longitude

Optional:
- hourly

### Example curl

```bash
curl "https://7jkbzrjv67.execute-api.ap-south-1.amazonaws.com/v1/weather?latitude=22.57&longitude=88.36&hourly=temperature_2m"
```


## 🔹 Route 3: /countries/{name}

### Description
Path parameter integration with:
https://restcountries.com/v3.1/name/{name}

Note:Added /{name} at the end of the url for correctly mapping the path parameter

### Example curl

```bash
curl "https://7jkbzrjv67.execute-api.ap-south-1.amazonaws.com/v1/countries/India"
```

## 🌍 CORS Configuration

CORS is enabled for all routes with the following settings:

- **Access-Control-Allow-Origin:** `*`
- **Access-Control-Allow-Methods:** `GET`
- **Access-Control-Allow-Headers:** `*`


## 📸 Screenshots

Screenshots are available in the `/screenshots` folder, showing:

- API Gateway resources and routes
- Testing of each routes
- Stage deployment (`v1`)

