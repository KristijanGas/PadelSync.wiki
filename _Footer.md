## Pokretanje na lokalnom računalu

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

### 3. u direktoriju PadelSync potrebno je napraviti datoteku ".env" ovog sadržaja:
`SECRET=RmAF32SSq3wx4u2kdlDNPjUt9NOJgoWaNWhgzZmAO4PPFno48qHwqd8eM2RajqVEyDkNr0xSWVo001hIlWdRS>`

`BASEURL=http://padelsync.online`

`CLIENTID=ImgptqzPWFVDTcVfJM8FHs5eL5tnVUh1`

`ISSUER=https://padelsync.eu.auth0.com`

`CLIENTSECRET=-WSc8zS2Pz-CnFp-lZCLhNPBNwCgDBoXlbaIL1JZAut6aXifCfol-1IlKhH-f0IL`




### 4. pokretanje aplikacije

`$ cd .../PadelSync`

`$ node server.js &`

`$ node auth_apis/app.js &`

`$ cd frontend`

`$ npm start`

### 5. aplikacija je sada aktivna na `https://localhost:3000`