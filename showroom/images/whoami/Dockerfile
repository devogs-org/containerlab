# whoami web servers of the data center: the binary of traefik/whoami (unchanged) on Alpine, whose busybox has the tools the topology
# needs to configure eth1 (`ip`; traefik/whoami is a scratch image) and to prime the MAC learning of the leaf (`ping`). Build before the deploy:
#   docker build --pull -t showroom/whoami:latest showroom/images/whoami
FROM traefik/whoami:latest AS whoami

FROM alpine:3.22
COPY --from=whoami /whoami /whoami
EXPOSE 80
ENTRYPOINT ["/whoami"]
