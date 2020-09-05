## Release
1) Push all commit, reclone repo, and snap login
```
$ snapcraft login
```
2) set git tag (배포서버)
```
$ git tag -a v1.2.1 -m "test goreleaser" 
```
3) run goreleaser (배포서버)
```
$ goreleaser release --rm-dist
```
4) docker hub release (맥북)
```
$ docker login
$ docker build --tag hahwul/dalfox:v2.0.0 .
$ docker push hahwul/dalfox:v2.0.0
``` 
5) github docker package (맥북)
```
$ cat ~/.config/docker_c | docker login docker.pkg.github.com -u hahwul --password-stdin
$ sudo docker tag hahwul/dalfox docker.pkg.github.com/hahwul/dalfox/dalfox:v2.0.0
$ sudo docker push docker.pkg.github.com/hahwul/dalfox/dalfox:v2.0.0
```

## Snapcraft
https://snapcraft.io/dalfox

## Homebrew
https://github.com/hahwul/homebrew-dalfox

## Dockerhub
https://hub.docker.com/r/hahwul/dalfox

## Pre-setting
https://goreleaser.com/quick-start/
1) Set git token
```
$export GITHUB_TOKEN="YOUR_GH_TOKEN"
```
2) Login snapcraft
```
$ snapcraft login
```
3) Login dockerhub
```
$ sudo docker login
```
4) Login github docker 
```
$ sudo docker login docker.pkg.github.com -u hahwul
```