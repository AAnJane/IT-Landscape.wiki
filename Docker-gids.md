# 1. Inleiding
Deze wiki toont alle basiskennis over Docker!

## Wat is docker?
Docker is een open-source platform dat is ontworpen om het bouwen, delen en uitvoeren van containers te vereenvoudigen.
## Wat is container?
Containers zijn lichte, draagbare, en zelfvoorzienende units die alles bevatten wat nodig is om een stuk software te laten draaien: code, runtime, systeemtools, systeemlibraries en instellingen. 
## Wat is image?
Image is een lichtgewicht, zelfstandig uitvoerbaar softwarepakket dat om een ​​geïsoleerd bestandssysteem uit te voeren. Dit omvat de code, runtime, systeemtools, systeemlibraries en instellingen. Een image kan worden gebruikt om één of meerdere containers te maken.
<img src="https://github.com/AAnJane/IT-Landscape/assets/159787775/0096cc7c-4e15-4ecf-b001-0e7e03b18536" width=50% height=50%>
## Hoe Docker gebruiken?
Een docker image kan worden gemaakt via een dockerfile, en docker image kan runnen container.

## Voordelen 
* Portabiliteit
* Isolatie 
* Schaalbaarheid
* Snelheid
* Eenvoudige configuratie
* Controle over resources

# 2. Installatie
- Installeer Docker Desktop via: https://www.docker.com/products/docker-desktop/
<img src="https://github.com/AAnJane/IT-Landscape/assets/159787775/ac4d3f64-367b-4796-addd-a8abb6c8d594" width=50% height=50%>
1. Open Docker Desktop
2. Typen in jouw command:
`docker run -dp 80:80 docker/getting-started`
* d: voer de container in de vrijstaande modus uit
* p: wijs poort 80 van de host toe aan poort 80 in de container
* docker/getting-started: image die je gebruikt
![image](https://github.com/AAnJane/IT-Landscape/assets/159787775/fcd05b66-c0f6-4354-ab14-ee94f6f5e2d0)


# 3. Basiscommando's
* docker run
* docker build
* docker ps
* docker images

# 4. Dockerfile

# 5. Docker Compose
