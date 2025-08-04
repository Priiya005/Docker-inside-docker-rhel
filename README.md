\# Docker Inside Docker (DIND) Setup on RHEL
\## ✅ Summary

Successfully set up Docker daemon with remote TCP access on RHEL using:

\- `dockerd -H tcp://0.0.0.0:2375 -H unix:///var/run/docker.sock \&`
\## 📸 Screenshots
\### 1. Docker Info
!\[docker info](screenshots/step1-docker-info.png)


\### 2. Hello World Test
!\[hello world](screenshots/step2-hello-world.png)


\### 3. Docker Daemon Startup
!\[dockerd start](screenshots/step3-dockerd-start.png)


\## 📘 Commands Used

```bash
pkill -f dockerd
rm -f /var/run/docker.pid /var/run/docker.sock
rm -rf /var/lib/docker
dockerd -H tcp://0.0.0.0:2375 -H unix:///var/run/docker.sock \&
docker info
docker run hello-world



