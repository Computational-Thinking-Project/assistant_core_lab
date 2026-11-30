# Lab 09 warm-up (D1-D4): hello API in a container

Owner: Tam (AI-WFox). Files copied from `lab09/practice/hello-docker/` on `lab09/sources`;
only the four TODO lines in `Dockerfile` were completed (D1 `FROM`, D2 `COPY` + `RUN pip install`,
D3 `COPY hello_api.py`, D4 `CMD uvicorn ... --host 0.0.0.0`). `hello_api.py` is unchanged.

## Run

```powershell
cd practice/hello-docker
docker build -t hello-api:1.0 .
docker run --rm -p 8000:8000 hello-api:1.0
# open http://localhost:8000/hello/Lan or http://localhost:8000/docs
```

## Evidence (Docker Desktop 29.9.3 server, Windows 11, 2026-11-30)

| Check | Result |
| :--- | :--- |
| `docker build -t hello-api:1.0 .` | built, 5 steps |
| `GET :8000/hello/Lan` | `{"message":"Hello, Lan!"}` |
| `GET :8000/square?n=7` | `{"n":7,"square":49}` |
| `GET :8000/courses/XYZ` | 404 `{"detail":"Course not found"}` |
| container log | `Uvicorn running on http://0.0.0.0:8000` |

Screenshots: `docs/evidence/tam-lab09-hello-docker-docs.png` (Swagger UI served from the container),
`docs/evidence/tam-lab09-hello-docker-hello.png` (port 8000) and
`docs/evidence/tam-lab09-hello-docker-hello-8001.png` (second container on port 8001).

## B.3 mini-exercises

1. **Second container on another port.** `docker run --rm -p 8001:8000 hello-api:1.0` ran next to
   the first one; `docker ps` listed both (`0.0.0.0:8000->8000/tcp` and `0.0.0.0:8001->8000/tcp`) and
   both answered `/hello/Lan`. One image, two identical containers.
2. **Change the greeting, rebuild as 1.1.** Only step `[5/5] COPY hello_api.py` ran again; steps 2-4
   were `CACHED`. The 1.1 container returned the new greeting. (The greeting change was a local
   experiment and is not committed.)
3. **Rebuild with no change.** Every step (`WORKDIR`, `COPY requirements.txt`, `RUN pip install`,
   `COPY hello_api.py`) was `CACHED`; the build finished in under a second.
4. **Add a comment to `requirements.txt`.** `[3/5] COPY requirements.txt` was no longer cached, so
   `[4/5] RUN pip install` and `[5/5] COPY hello_api.py` ran again too. Docker compares the file
   content, not its meaning, and once one layer changes every later layer is rebuilt. That is why the
   dependency install comes before the code copy: code changes often, dependencies rarely.
