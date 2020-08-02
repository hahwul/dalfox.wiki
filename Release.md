## Release
1) Push all commit
2) set git tag
```
$ git tag -a v1.2.1 -m "test goreleaser" 
```
3) run goreleaser
```
$ goreleaser release --rm-dist
```
4) docker release
```
$ sudo docker push hahwul/dalfox:v1.2.1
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