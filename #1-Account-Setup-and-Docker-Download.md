### Objectives
1. Set up account and Student Wiki page
2. Download Docker 
3. Create new image and container from BCB420 Dockerfile
***
### 1.1 Docker Concepts
* Docker: similar to virtual machines to run same packages, versions, etc.
* Container: instance of an image
* Image: container blueprint

### 1.2 Downloading Docker
* I already had Docker installed, so I had to just update it to the newest version.

### 1.3 Creating New Container from Image
* Run the following commands:
```
docker pull risserlin/bcb420-base-image:winter2026-arm64
```
```
docker run -e PASSWORD=changeit  -v "$(pwd)":/home/rstudio/projects -p 8787:8787 risserlin/bcb420-base-image:winter2024-arm64
```
* Opening `http://localhost:8787/` opens up this page:
<img width="1438" height="662" alt="Screenshot 2026-01-09 at 12 07 25 PM" src="https://github.com/user-attachments/assets/2e26f1f1-42d5-40bc-bdcc-af19d5e257c8" />






