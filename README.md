# My Docker Notes

## The idea

```
Dockerfile  --build-->  Image  --run-->  Container
 (recipe)              (mould)          (running app)
```

- **Dockerfile**: instructions for making an image.
- **Image**: a ready-made pack of an app and what it needs.
- **Container**: a running (or stopped) copy made from an image.

## Check the setup

| Command | What it does |
|---|---|
| `docker --version` | Shows the Docker version |
| `docker run hello-world` | Tests that Docker works |

## See what I have

| Command | What it does |
|---|---|
| `docker images` | Lists images |
| `docker ps` | Lists running containers |
| `docker ps -a` | Lists all containers, including stopped ones |

## Life of a container

| Command | What it does |
|---|---|
| `docker run -d --name demo -p 127.0.0.1:8082:80 nginx:alpine` | Creates and starts a new container |
| `docker stop demo` | Stops it |
| `docker start demo` | Starts the same container again |
| `docker rm demo` | Deletes it (stop it first) |

Parts of the `run` command:

- `-d`: run in the background
- `--name demo`: name of the container
- `-p 127.0.0.1:8082:80`: laptop port 8082 goes to container port 80, reachable only from my laptop
- `nginx:alpine`: image to use

`run` is for making a **new** container. `start` is for one that **already exists**.

## Look inside

| Command | What it does |
|---|---|
| `docker logs demo` | Shows what the container has printed |
| `docker exec -it demo sh` | Opens a terminal inside the running container |
| `exit` | Leaves the container |

## Make my own image

Files in one folder:

`index.html`

```html
<h1>Hello, this is my own image</h1>
```

`Dockerfile`

```dockerfile
FROM nginx:alpine
COPY index.html /usr/share/nginx/html/
```

- `FROM`: the image to start from
- `COPY`: copies my file into the image

Build and run (inside that folder):

```bash
docker build -t mypage .
docker run -d --name page -p 127.0.0.1:8083:80 mypage
```

`-t mypage` names the image. The `.` means "use this folder".

Open http://localhost:8083

## Redeploy after changing a file

The image holds a **copy** of my files, so I must build again.

```bash
docker build -t mypage .
docker stop page
docker rm page
docker run -d --name page -p 127.0.0.1:8083:80 mypage
```

## Errors I have seen

| Error | Reason | Fix |
|---|---|---|
| `permission denied ... docker.sock` | My user was not allowed to use Docker | `sudo usermod -aG docker $USER`, then restart |
| `"/index.hhtml": not found` | Typo in the file name | Correct it in the Dockerfile |
| `/user/share/...` in Dockerfile | Typo, the folder is `/usr/` | Use `/usr/share/nginx/html/` |

## HTTP codes in logs

- `200`: OK
- `304`: not changed, the browser uses its saved copy
- `404`: not found
- `502`: bad gateway (the proxy cannot reach the app)
