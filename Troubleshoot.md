# Troubleshooting

To get to know which directories are being mounted to a container run the
command:

```shell
docker inspect -f '{{ range .Mounts }}{{ .Type }}: {{ .Source }} -> {{ .Destination }}{{ println }}{{ end }}' [container_name]
```
