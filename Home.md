Welcome to the grafain wiki!

## Getting started with Chilinet 🌶
Chilinet is a lightweight demo network to try out Grafain and tools.

* Basic [dashboard](../tree/master/cmd/grafainboard): https://board-chilinet.grafain.net
* RPC endpoint: https://rpc-chilinet.grafain.net
* P2P endpoint: `f9744dde5b16e1f760333d2d3788ee96975bd467@p2p-chilinet.grafain.net:26656`

### GrafainCLI - command line client

#### Download Linux binary 
A prebuild artifact is available at the [release page](https://github.com/alpe/grafain/releases)
#### Build on your machine
```sh
go get -u github.com/alpe/grafain/...
go install ./cmd/grafaincli
```

```sh
export GRAFAINCLI_TM_ADDR=https://rpc-chilinet.grafain.net:443
```

* Use docker:
```sh
docker run -it --rm --env GRAFAINCLI_TM_ADDR=https://rpc-chilinet.grafain.net\
  alpetest/grafaincli:latest \
  query -path=/artifacts
```

