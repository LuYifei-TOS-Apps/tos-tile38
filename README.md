# Tile38 for TOS 7

This package runs Tile38 1.38.0 as UID and GID `1000`. It listens on the NAS loopback at port `19298`. Use a Tile38 client or issue commands locally through its HTTP interface.

```sh
curl --data 'SET examples sample POINT 1.25 2.5' http://127.0.0.1:19298/
curl --data 'GET examples sample OBJECT' http://127.0.0.1:19298/
```

The second command returns a GeoJSON point. The service stores its append-only data and configuration in `DockerAppData/tile38` on the selected volume. Stop the app before copying that directory for backup. Keep the local endpoint protected and configure authentication and encrypted transport before exposing it to other clients.

[Privacy policy](PRIVACY.md) · [Tile38 protocols](https://tile38.com/topics/network-protocols) · [Upstream license](https://github.com/tidwall/tile38/blob/1.38.0/LICENSE)
