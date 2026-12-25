<p align="center">
  <img src="assets/lumedesk-256.png" alt="LumeDesk" width="128"><br>
  <b>LumeDesk</b><br>
  Acesso remoto, VPN mesh e RMM num só aplicativo auto-hospedado, escrito 100% em Lume<br><br>
  <a href="#recursos">Recursos</a> •
  <a href="#compilando">Compilar</a> •
  <a href="#servidor-próprio">Servidor próprio</a> •
  <a href="#estrutura">Estrutura</a> •
  <a href="SECURITY.md">Segurança</a><br>
  [<a href="README.md">English</a>]
</p>

> [!CAUTION]
> **Aviso sobre uso indevido:** os desenvolvedores do LumeDesk não apoiam nenhum uso antiético ou ilegal deste software. Uso indevido, como acesso sem autorização, controle ou invasão de privacidade, é contra as nossas regras. Os autores não se responsabilizam pelo mau uso do aplicativo.

O LumeDesk substitui três tipos de ferramenta por um programa só: acesso remoto (como TeamViewer, AnyDesk ou RustDesk), VPN mesh zero-trust (como Tailscale ou Headscale) e gerenciamento remoto, o RMM (como MeshCentral ou Tactical RMM). O servidor é seu: os dados e as chaves ficam com você.

O mesmo `lumedesk` é instalado em todo computador. Sem comando, ele vira um nó da sua rede; com um comando, abre uma sessão, dá suporte rápido ou roda o coordenador ou o relay.

Tudo é escrito na linguagem [Lume](#por-que-lume): criptografia, TLS 1.3, QUIC, Noise, protobuf, JSON, H.264, a VPN e a interface, sem bibliotecas de terceiros.

> [!NOTE]
> O LumeDesk é novo (versão 0.4.x). O mesmo aplicativo roda no Windows e no Linux x86_64 (desktops X11): acesso remoto, a VPN, o ícone perto do relógio, o coordenador e o relay. Espere arestas, e relate o que achar.

## Recursos

**Acesso remoto**
- Tela com baixa latência em H.264 (pela GPU quando disponível), vários monitores, cor 4:4:4, área de transferência (texto, imagens e arquivos), arrastar e soltar, transferência de arquivos que retoma de onde parou e nunca sobrescreve.
- Suporte rápido com ID fixo de 9 dígitos; acesso por senha, por código de uso único ou pedindo à pessoa no computador.
- Terminal remoto (só como o usuário logado, nunca SYSTEM), áudio, chat, gravação de sessão (`.ldrec`) e reprodutor.
- Abas e prévias para muitas sessões, catálogo de endereços, Wake-on-LAN e sessão ao vivo compartilhada com um colega (só para ver ou com controle).
- Troca de senha com SRP-6a, sem a senha trafegar; TOTP, Windows Hello e chaves de acesso (passkeys).

**VPN mesh**
- Conexão direta entre os computadores, atravessando NAT, com relay como reserva (também em TLS na porta 443, para redes que só liberam HTTPS).
- Cada computador ganha um endereço virtual e um nome `*.lume` servido ao sistema operacional; rotas de sub-rede e exit nodes.
- Políticas de acesso em HuJSON, pedidos de acesso com um ou dois aprovadores e troca de chaves híbrida pós-quântica (X25519 + ML-KEM-768).
- Entrar numa rede com um único código de convite (`lumedesk --join ldi_...`).

**Gerenciamento (RMM)**
- Inventário, scripts e tarefas, avisos para todas as máquinas, atualização automática assinada com reversão.
- Painel web em HTTPS para o operador, com login único OIDC e SCIM.
- Servidor MCP para agentes de IA trabalharem com as suas máquinas sob as mesmas políticas.

## Por que Lume

Lume é uma linguagem de programação com verificação formal embutida: as funções levam contratos `requires`/`ensures`, e cada módulo tem `law`s que o compilador prova. O LumeDesk usa isso nas partes em que um bug vira falha de segurança: todo tamanho lido da rede é conferido antes de alocar, nonces e janelas anti-replay são provados, e segredos são comparados em tempo constante.

O único código que não é Lume é o que o sistema operacional já oferece (DLLs do sistema no Windows) e o driver Wintun da WireGuard LLC, distribuído sem modificação em `assets/wintun/`, sob a licença dele.

## Download

Os pacotes prontos estão na página de [Releases](../../releases):

- `lumedesk-setup-<versão>.exe`: instalador do Windows, assinado.
- `lumedesk-<versão>-linux-x86_64.tar.gz`: o aplicativo para Linux (um binário estático). Rode `sudo ./lumedesk install` para instalar o serviço, a entrada no menu e o ícone perto do relógio.
- `SHA256SUMS`: confira os arquivos com `sha256sum -c SHA256SUMS`.

## Compilando

Você precisa do toolchain da Lume (Lume 1.2.0, edição 2026, entrega 2026.51.30 ou mais nova). Rode o `lume` pelo PowerShell ou cmd no Windows, ou por um shell Linux.

Checar, testar, provar e conferir a formatação de todos os módulos:

```sh
lume run scripts/verify.src             # check + test + prove + fmt --check em src/
lume run scripts/verify.src --certify   # inclui certify nos módulos de criptografia e protocolo
lume verify --jobs=2 src/bin/lumedesk.src
```

Compilar o aplicativo para Windows:

```powershell
lume build --subsystem windows --manifest assets/lumedesk.manifest --icon assets/lumedesk.ico src/bin/lumedesk.src -o lumedesk.exe
```

Compilar o aplicativo para Linux x86_64 (um binário estático, sem dependências), ou só o servidor e o relay:

```sh
lume build --profile release src/bin/lumedesk.src -o lumedesk
lume build src/bin/lumedesk-server.src -o lumedesk-server
lume build src/bin/lumedesk-relay.src -o lumedesk-relay
```

O aplicativo inteiro é grande: dê memória ao compilador (por exemplo `LUME_HEAP_CAP=8GB`) e um tempo limite longo (`--build-timeout-ms 1800000`).

## Servidor próprio

Um computador da rede roda o coordenador, e pelo menos um roda um relay. No Windows, `lumedesk network setup` faz isso por você (domínio, painel, certificado e o primeiro administrador). Num servidor Linux:

```sh
./lumedesk-server --help
./lumedesk-relay --help
```

| Porta | Protocolo | Para quê |
| --- | --- | --- |
| 443 | TCP | relay em TLS 1.3 e, pelo ALPN, o coordenador |
| 3478 | UDP | STUN, para cada nó descobrir o próprio endereço público e conectar direto |
| 8444 | TCP | painel web do operador (opcional; abra só para os seus operadores) |

A conexão direta entre os nós não precisa de porta no servidor. Depois, gere um convite com `lumedesk invite` e coloque os outros computadores na rede com `lumedesk --join ldi_...`.

## Estrutura

A tabela de pastas está no [README em inglês](README.md#file-structure).

## Contribuindo

Contribuições são bem-vindas. Leia antes o [CONTRIBUTING.md](.github/CONTRIBUTING.md) e o [Código de Conduta](.github/CODE_OF_CONDUCT.md). Problemas de segurança são relatados em particular, como explica o [SECURITY.md](SECURITY.md), nunca numa issue pública.

## Licença

O LumeDesk é software livre sob a [GNU Affero General Public License v3.0](LICENSE). O Wintun é distribuído sob a licença dele ([assets/wintun/LICENSE.txt](assets/wintun/LICENSE.txt)).
