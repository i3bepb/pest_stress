## Try Pest plugin Stressless

Build local image with local user (1000:1000)
```shell
docker build -f Dockerfile -t pest_stress:1.0.0 --build-arg LOCAL_USER_ID_ARG=1000 --build-arg LOCAL_GROUP_ID_ARG=1000 .
```

Composer install
```shell
docker run -it --rm -v $(pwd)/application:/home/www-data/application pest_stress:1.0.0 composer install
```

### Run against a container IP

Use the name or ID of the HTTP container you want to test, such as the other project's Nginx container. Replace `1937118d41f7` with its name or ID. This command shows the container's IP on each Docker network.

```shell
docker inspect -f '{{range $name, $network := .NetworkSettings.Networks}}{{println $name $network.IPAddress}}{{end}}' 1937118d41f7
```

Suppose the output is `other_project_default 172.18.0.5` and Nginx listens on port 80. Attach Pest to `other_project_default` so it can reach that IP. `172.17.0.1` is commonly the default bridge gateway. To use the host gateway instead, publish the web service's port on the host and use that published port in the URL.

To run the test from an interactive shell, start the container with `sh`.

```shell
docker run --rm -it --network other_project_default -v "$PWD/application:/home/www-data/application" pest_stress:1.0.0 sh
```

Run the test inside the container. `exit` closes the shell and `--rm` removes the container.

```shell
./vendor/bin/pest stress http://172.18.0.5 --concurrency=5 --get
exit
```

To run the same test in one command, pass Pest as the container command. The container exits when Pest finishes, and `--rm` removes it.

```shell
docker run --rm --network other_project_default -v "$PWD/application:/home/www-data/application" pest_stress:1.0.0 ./vendor/bin/pest stress http://172.18.0.5 --concurrency=5 --get
```

### Run against a Compose service name

On a shared Compose network, Docker resolves service names. For example, if the other project has a service named `nginx` on `other_project_default`, attach Pest to that network and use `http://nginx`. Use the port that Nginx listens on inside its container if it differs from port 80.

```shell
docker run --rm --network other_project_default -v "$PWD/application:/home/www-data/application" pest_stress:1.0.0 ./vendor/bin/pest stress http://nginx --concurrency=5 --get
```
