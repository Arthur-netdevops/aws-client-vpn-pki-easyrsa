# 05 - Création de la PKI EasyRSA

```bash
./easyrsa init-pki
./easyrsa build-ca
./easyrsa build-server-full server nopass
./easyrsa build-client-full laptop nopass
```
