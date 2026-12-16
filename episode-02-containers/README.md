# Episode 2 – Images and containers

Video (Persian narration): **Kiwi AI Persian** – Docker course, episode 2.
All commands follow the official Docker documentation (checked 2026-12-16).

**Result:** an nginx web server in a container, opened in your browser – with your own text on the page.

## 1. Image vs. container

- An **image** is read-only (the recipe). It never changes.
- A **container** is a running copy of an image (the cake). Docker adds a thin **writable layer** on top for each container.
  Changes made inside a container stay in that layer only.
- Image names have a **name** and a **tag**: `nginx:alpine`. No tag means `latest`.
  For real projects, always write the exact tag.

```powershell
docker pull nginx     # download the image, does not run it
docker images         # list images (REPOSITORY, TAG, IMAGE ID, CREATED, SIZE)
```

## 2. Your first web server

```powershell
docker run -d -p 8080:80 --name web nginx
```

| Part | Meaning |
|---|---|
| `run` | create a container from the image and start it |
| `-d` | detached: runs in the background, your terminal stays free; prints the container ID |
| `-p 8080:80` | port 8080 on your computer → port 80 in the container (left = host, right = container) |
| `--name web` | a name you choose (otherwise Docker picks a random one) |

Open http://localhost:8080 → "Welcome to nginx!"

```powershell
docker ps             # running containers
docker ps -a          # all containers, also stopped ones
```

## 3. Logs and going inside

```powershell
docker logs web       # one line per visit
docker logs -f web    # follow live; Ctrl+C stops watching, the container keeps running
docker exec -it web sh
```

Inside the container:

```sh
echo "Hello from Kiwi!" > /usr/share/nginx/html/index.html
exit
```

Refresh the browser → your text. A second container from the same image still shows the original page:

```powershell
docker run -d -p 8081:80 --name web2 nginx    # http://localhost:8081
```

⚠️ Editing files with `exec` is for tests and debugging only – the change is gone when the container is removed.
The right way: your own image with a **Dockerfile** (episode 3) and **volumes** for data (episode 4).

## 4. Life cycle: stop, start, remove

```powershell
docker stop web       # Exited – stopped, not removed
docker start web      # your text is still there
docker rm web         # error if the container is running
docker rm -f web      # force remove (or stop first, then rm)
docker rm -f web2
docker run --rm -it ubuntu bash   # removed automatically after exit
docker container prune            # remove all stopped containers (asks first)
docker rmi nginx                  # remove an image (only if no container uses it)
```

## 5. Environment variables

```powershell
docker run -d --name db postgres                               # stops right away
docker ps -a                                                   # Exited (1)
docker logs db
# Error: Database is uninitialized and superuser password is not specified.
docker rm db
docker run -d --name db -e POSTGRES_PASSWORD=mysecret postgres # keeps running
```

`-e NAME=value` sets an environment variable. The password here is for practice only – secrets are covered in episode 8.

## Troubleshooting

**`Bind for 0.0.0.0:8080 failed: port is already allocated`** – another container or program already uses port 8080.
Stop the other one, or change the **left** number: `-p 8082:80`. Keep the right number (nginx listens on 80).

**A container stops by itself?** Run `docker logs <name>` first.

**Connecting from Iran:** Docker Hub may answer with `403 Forbidden` because of US sanctions – options in episode 9.

## Cheat sheet

| Command | What it does |
|---|---|
| `docker pull IMAGE` | download an image |
| `docker images` | list images |
| `docker run -d -p HOST:CONTAINER --name NAME IMAGE` | start a container in the background with a port |
| `docker ps` / `docker ps -a` | running / all containers |
| `docker logs [-f] NAME` | show / follow the logs |
| `docker exec -it NAME sh` | open a shell inside a running container |
| `docker stop` / `docker start NAME` | stop / start again |
| `docker rm [-f] NAME` | remove a container |
| `docker run --rm ...` | remove automatically after exit |
| `docker container prune` | remove all stopped containers |
| `docker rmi IMAGE` | remove an image |
| `-e NAME=value` | set an environment variable |

## Checklist

- [ ] `docker pull nginx` + `docker images`
- [ ] nginx runs on http://localhost:8080
- [ ] `docker ps`, `docker logs -f web`
- [ ] page text changed with `docker exec`, `web2` on 8081 shows the original page
- [ ] `stop` / `start` / `rm -f` tried
- [ ] postgres runs with `-e POSTGRES_PASSWORD=...`

## Sources

- https://docs.docker.com/reference/cli/docker/container/run/
- https://docs.docker.com/reference/cli/docker/container/logs/
- https://docs.docker.com/engine/network/port-publishing/
- https://docs.docker.com/desktop/troubleshoot-and-support/troubleshoot/topics/
- https://hub.docker.com/_/nginx
- https://hub.docker.com/_/postgres
