Welcome to the grafain wiki!

## Getting started with ~~Chilinet 🌶~~
🚧 Network currently down. (to save 💸, please ping me)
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

### Fullnode
A fullnode is a node that processes every block. Validators are fullnodes that also sign new blocks.
Within Grafain the fullnode component runs the state machine and persists all state.

#### Setup local environment
```sh
docker run \
    -v ${WORK_DIR}:/tmhome \
    -it \
    --rm \
    iov1/tendermint:v0.31.11-iov1 init \
        --home /tmhome
```
This creates a Tendermint `config/` and `data/` dir with defaults configs and empty state.

#### Copy Genesis
```sh
rm -f ${WORK_DIR}/config/genesis.json
curl --fail https://rpc-chilinet.grafain.net/genesis | jq '.result.genesis' > ${WORK_DIR}/config/genesis.json
```

#### Start local Grafain instance
`WORK_DIR` should contain `tls.crt` and `tls.key`.
```sh
 docker run -it \
    -v ${WORK_DIR}:/grafain \
    -v ~/.kube:/.kube \
    alpetest/grafain:manual \
                -home=/grafain  \
                -hook-certs=/grafain \
                -hook-address=0.0.0.0:8443 \
                -kubeconfig=/.kube/config \
        start \
        -bind=unix:///grafain/app.sock
```
Note that you need to mount a Kubernetes config into the container `.kube/config`.

* Start Tendermint and connect on `unix socket`.
```sh
docker run -v ${WORK_DIR}:/tmhome  \
    -p 26656:26656 \
    -p 26657:26657 \
    -it \
    --rm \
    iov1/tendermint:v0.31.9-iov1 \
        node \
        --home /tmhome \
        --proxy_app="unix:///tmhome/app.sock" \
        --p2p.persistent_peers="abb90111ef43e0d764b7ccdb7dbb81122da1dcde@p2p-chilinet.grafain.net:26656" \
        --p2p.seeds="abb90111ef43e0d764b7ccdb7dbb81122da1dcde@p2p-chilinet.grafain.net:26656"
```