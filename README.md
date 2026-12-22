<p align="center"><img src="imagens/icone.png" width="96" alt="ssp"></p>
<h1 align="center">ssp optimizer</h1>
<p align="center">Otimiza o PC pra jogos e deixa você voltar tudo como era. Windows e Linux.</p>
<p align="center">
<a href="https://github.com/3hic/ssp-optimizer/releases/latest/download/ssp.exe"><img src="imagens/baixar-windows.png" width="420" alt="Baixar o ssp para Windows"></a><br>
<a href="https://github.com/3hic/ssp-optimizer/releases/latest/download/ssp_1.0.0_amd64.deb"><img src="imagens/baixar-linux.png" width="420" alt="Baixar o ssp para Linux"></a>
</p>
<p align="center">Quer com a documentação junto (leia-me e licenças)? <a href="https://github.com/3hic/ssp-optimizer/releases/latest/download/ssp-1.0.0-windows.zip"><b>Zip do Windows</b></a> · <a href="https://github.com/3hic/ssp-optimizer/releases/latest/download/ssp-1.0.0-linux.tar.gz"><b>Pacote do Linux</b></a></p>
<p align="center"><sub>A versão Linux é de <b>teste</b>: ainda não foi conferida num PC com Linux de verdade.</sub></p>

![Tela inicial do ssp](imagens/1-inicio.png)

## O que ele faz

- **Ajustes** de jogos, sistema, privacidade e placa de vídeo. Cada um explica o que você ganha e o que perde, e os arriscados ficam separados dos recomendados.
- **Overlay** com FPS, processador, placa de vídeo, temperatura e memória por cima do jogo. Você escolhe o que aparece.
- **Máquina**: peças, temperaturas e a versão exata do Windows, com alerta quando a placa de vídeo ou o SSD esquenta demais.
- **Drivers**: procura versão nova no Windows Update e na NVIDIA.
- **Jogos**: prioridade alta por jogo e um modo jogo que fecha o que está pesando.
- **Limpeza** de arquivos temporários.

| Máquina | Ajustes | Jogos |
|---|---|---|
| ![Peças e temperaturas](imagens/2-maquina.png) | ![Lista de ajustes](imagens/3-ajustes.png) | ![Overlay de FPS](imagens/4-jogos.png) |

## Como usar no Windows

1. Clique no botão **Baixar para Windows** e abra o `ssp.exe`. Não tem instalação.
2. O Windows pede permissão de administrador, porque os ajustes mexem no sistema.
3. O app ainda não tem assinatura digital, então o SmartScreen pode avisar que o editor é desconhecido. Se você baixou daqui, clique em **Mais informações** e em **Executar assim mesmo**.

Funciona no Windows 10 e 11 de 64 bits. Usa o WebView2 da Microsoft, que já vem com o Edge.

## Como usar no Linux (versão de teste)

- **Mint, Ubuntu, Debian, Zorin e Pop!_OS:** baixe o `.deb` no botão preto e abra com dois cliques.
- **Fedora, Arch, openSUSE e outros:** baixe o [pacote do Linux](https://github.com/3hic/ssp-optimizer/releases/latest/download/ssp-1.0.0-linux.tar.gz), extraia e rode `sh instalar.sh` dentro da pasta.

Só 64 bits. O ssp pede a senha quando vai mexer no sistema. No Linux ele não instala driver: abre o gerenciador da distribuição. Deu erro? Rode `ssp` no terminal e conte o que apareceu em [Issues](https://github.com/3hic/ssp-optimizer/issues).

## Como desfazer

Abra **Segurança** e clique em **Desfazer tudo**. O ssp guarda o valor antigo de cada ajuste antes de mudar. Só a limpeza não tem volta.

Pra tirar o app, desfaça os ajustes antes. No Windows, apague o `ssp.exe` e a pasta `%LOCALAPPDATA%\ssp`. No Linux, rode `sudo apt remove ssp` ou o `desinstalar.sh`.

## Privacidade

Sem conta, sem anúncio e sem coleta de dados. O ssp só usa a internet quando você procura ou baixa um driver, ou abre o site de um fabricante.

## Conferir o arquivo

SHA-256 da versão 1.0.0:

```
7c35715a2f179a951fbea2cf5306e53537ef5e5bdcfae86b489083a16f06baec  ssp.exe
19af5e9ce69c83f73cfea0824f90cf3f1692eadceae7b8e3cdbec362966e91b3  ssp-1.0.0-windows.zip
2e2a28ad92d297a29c27da42c8f024144b7ffc3ca18be8a0b15169521097c598  ssp_1.0.0_amd64.deb
f06d2b7ea5495cc331e164ab3ea6a95d12b148fe38379bbe7b8961e03d2eb7dd  ssp-1.0.0-linux.tar.gz
```

## Licença

Gratuito e de código fechado. Todos os direitos reservados. Este repositório tem só a página e os downloads. As partes de outras pessoas estão em [licencas.txt](licencas.txt). As marcas e as capas dos jogos são dos donos delas.

<p align="center">
<a href="https://github.com/3hic/ssp-optimizer/releases/latest/download/ssp.exe"><img src="imagens/baixar-windows.png" width="420" alt="Baixar o ssp para Windows"></a><br>
<a href="https://github.com/3hic/ssp-optimizer/releases/latest/download/ssp_1.0.0_amd64.deb"><img src="imagens/baixar-linux.png" width="420" alt="Baixar o ssp para Linux"></a>
</p>

Feito por w/roubafintech
