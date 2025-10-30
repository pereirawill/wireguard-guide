# wireguard-guide

# Guia de Instalação e Configuração do WireGuard

## Configuração do Servidor (Ubuntu 25.04)

### 1. Instalar o WireGuard

```bash
sudo apt update
sudo apt install wireguard
```

### 2. Gerar as Chaves do Servidor

```bash
wg genkey | sudo tee /etc/wireguard/private.key
sudo chmod 600 /etc/wireguard/private.key
sudo cat /etc/wireguard/private.key | wg pubkey | sudo tee /etc/wireguard/public.key
```

### 3. Ativar o Encaminhamento de IP (Permanente)

```bash
echo "net.ipv4.ip_forward=1" | sudo tee -a /etc/sysctl.conf
sudo sysctl -p
```

Verificar se está ativado:
```bash
cat /proc/sys/net/ipv4/ip_forward
```
Deve retornar `1`.

### 4. Configurar o Firewall (Opcional mas Recomendado)

```bash
sudo ufw allow ssh
sudo ufw allow 51820/udp
sudo ufw enable
```

### 5. Criar o Arquivo de Configuração do Servidor

Criar o arquivo `/etc/wireguard/wg0.conf`:

```bash
sudo nano /etc/wireguard/wg0.conf
```

Adicionar o seguinte conteúdo (substituir os valores conforme necessário):

```ini
[Interface]
PrivateKey = <conteúdo de /etc/wireguard/private.key>
Address = 10.0.0.1/24
ListenPort = 51820

PostUp = iptables -A FORWARD -i wg0 -j ACCEPT
PostUp = iptables -A FORWARD -o wg0 -j ACCEPT
PostUp = iptables -t nat -A POSTROUTING -o ens3 -j MASQUERADE
PostDown = iptables -D FORWARD -i wg0 -j ACCEPT
PostDown = iptables -D FORWARD -o wg0 -j ACCEPT
PostDown = iptables -t nat -D POSTROUTING -o ens3 -j MASQUERADE

[Peer]
PublicKey = <chave_publica_do_cliente_windows>
AllowedIPs = 10.0.0.3/32
```

**Notas importantes:**
- Cole a chave privada do servidor (sem aspas) no campo `PrivateKey`
- `ens3` é a interface de rede (verifique com `ip route | grep default`)
- `57.128.170.183` é o IP público do servidor
- A `PublicKey` do Peer será a chave pública gerada pelo cliente Windows

### 6. Iniciar o Túnel WireGuard

```bash
sudo wg-quick up wg0
sudo systemctl enable wg-quick@wg0  # Iniciar automaticamente no boot
```

### 7. Verificar o Status

```bash
sudo wg show
```

### 8. Adicionar Novos Clientes

Para adicionar mais clientes, edite `/etc/wireguard/wg0.conf` e adicione novos blocos `[Peer]`:

```bash
sudo nano /etc/wireguard/wg0.conf
```

Adicione:
```ini
[Peer]
PublicKey = <chave_publica_do_novo_cliente>
AllowedIPs = 10.0.0.4/32
```

Reinicie o WireGuard:
```bash
sudo wg-quick down wg0 && sudo wg-quick up wg0
```

---

## Configuração do Cliente (Windows)

### 1. Baixar e Instalar o WireGuard

- Baixe em: https://www.wireguard.com/install/
- Instale o cliente oficial do WireGuard para Windows

### 2. Criar a Configuração do Cliente

1. Abra o aplicativo WireGuard
2. Clique em **"Add Tunnel"** → **"Add empty tunnel..."**
3. O app irá gerar automaticamente uma `PrivateKey`
4. A `PublicKey` aparecerá na parte inferior da janela

### 3. Configurar o Cliente

Substitua o conteúdo pela configuração abaixo:

```ini
[Interface]
PrivateKey = <chave privada gerada automaticamente pelo app>
Address = 10.0.0.3/24
DNS = 1.1.1.1

[Peer]
PublicKey = <chave_publica_do_servidor de /etc/wireguard/public.key>
Endpoint = 57.128.170.183:51820
AllowedIPs = 0.0.0.0/0
PersistentKeepalive = 25
```

**Notas importantes:**
- Use um IP diferente para cada cliente (10.0.0.3, 10.0.0.4, etc.)
- A `PublicKey` em `[Peer]` é a chave pública DO SERVIDOR
- `Endpoint` é o IP público do servidor + porta 51820
- `AllowedIPs = 0.0.0.0/0` roteia todo o tráfego pela VPN

### 4. Adicionar a Chave Pública do Cliente ao Servidor

1. Copie a `PublicKey` mostrada no aplicativo Windows (parte inferior da janela)
2. No servidor Ubuntu, edite o arquivo de configuração:
   ```bash
   sudo nano /etc/wireguard/wg0.conf
   ```
3. Adicione um novo bloco `[Peer]` com a chave pública do Windows
4. Reinicie o WireGuard no servidor:
   ```bash
   sudo wg-quick down wg0 && sudo wg-quick up wg0
   ```

### 5. Ativar o Túnel no Windows

No aplicativo WireGuard, clique em **"Activate"** ao lado do túnel criado.

### 6. Verificar a Conexão

- Status deve aparecer como "Active" no app
- Seu tráfego de internet agora passa pelo servidor VPN
- Verifique seu IP público em: https://whatismyipaddress.com/
- Deve mostrar o IP do servidor: `57.128.170.183`

---

## Comandos Úteis

### No Servidor Ubuntu:

**Iniciar o túnel:**
```bash
sudo wg-quick up wg0
```

**Parar o túnel:**
```bash
sudo wg-quick down wg0
```

**Ver status e clientes conectados:**
```bash
sudo wg show
```

**Reiniciar o túnel:**
```bash
sudo wg-quick down wg0 && sudo wg-quick up wg0
```

**Ver logs:**
```bash
sudo journalctl -u wg-quick@wg0 -f
```

---

## Solução de Problemas

### Cliente não consegue conectar:
- Verifique se o firewall está permitindo a porta 51820/udp
- Confirme que o IP do servidor está correto no cliente
- Verifique se as chaves públicas estão corretas em ambos os lados

### Internet não funciona através da VPN:
- Verifique se o encaminhamento de IP está ativado: `cat /proc/sys/net/ipv4/ip_forward`
- Confirme que as regras iptables estão ativas: `sudo iptables -t nat -L`
- Verifique se a interface `ens3` está correta no PostUp/PostDown

### Ver se o túnel está ativo:
```bash
sudo wg show
```

Deve mostrar o peer conectado com "latest handshake" recente.

---

## Informações de Rede

- **IP do Servidor VPN:** 57.128.170.183
- **Interface de Rede do Servidor:** ens3
- **Rede da VPN:** 10.0.0.0/24
- **IP do Servidor na VPN:** 10.0.0.1
- **IPs dos Clientes:** 10.0.0.3, 10.0.0.4, etc.
- **Porta WireGuard:** 51820/udp

---

## Segurança

- Mantenha as chaves privadas seguras e nunca as compartilhe
- Use IPs únicos para cada cliente
- Configure o firewall (ufw) para proteger o servidor
- Considere alterar a porta padrão 51820 para uma porta diferente se desejar