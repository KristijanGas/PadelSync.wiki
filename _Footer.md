## Lokalna instalacija i pokretanje aplikacije

### 0. potrebni programi:
* git
* npm
* uređivač teksta

### 1. kloniranje repozitorija
`git clone https://github.com/KristijanGas/PadelSync/wiki/_Footer/_edit`

### 2. instaliranje node modula
`$ cd PadelSync`

`$ npm install`

`$ cd frontend`

`$ npm install`

`$ cd .. # povratak u direktorij PadelSync`


### 3. u direktorij PadelSync potrebno je staviti .env datoteku s odgovarajućim sadržajem



### 4. pokretanje aplikacije

`$ cd .../PadelSync`

`$ node server.js &`

`$ node auth_apis/app.js &`

`$ cd frontend`

`$ npm start`

### 5. aplikacija je pokrenuta na `https://localhost:3000`