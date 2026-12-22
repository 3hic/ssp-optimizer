<p align="center"><img src="imagens/icone.png" width="96" alt="ssp"></p>
<h1 align="center">ssp optimizer</h1>
<p align="center">Otimiza o Windows pra jogos e deixa você voltar tudo como era.</p>
<p align="center"><a href="https://github.com/3hic/ssp-optimizer/releases/latest/download/ssp.exe"><img src="imagens/baixar.png" width="420" alt="Baixar o ssp para Windows"></a></p>
<p align="center"><a href="https://github.com/3hic/ssp-optimizer/releases/latest/download/ssp-1.0.0-windows.zip">Prefiro em zip</a></p>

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

## Como usar

1. Clique no botão **Baixar para Windows** e abra o `ssp.exe`. Não tem instalação.
2. O Windows pede permissão de administrador, porque os ajustes mexem no sistema.
3. O app ainda não tem assinatura digital, então o SmartScreen pode avisar que o editor é desconhecido. Se você baixou daqui, clique em **Mais informações** e em **Executar assim mesmo**.

Funciona no Windows 10 e 11 de 64 bits. Usa o WebView2 da Microsoft, que já vem com o Edge.

## Como desfazer

Abra **Segurança** e clique em **Desfazer tudo**. O ssp guarda o valor antigo de cada ajuste antes de mudar. Só a limpeza não tem volta.

Pra tirar o app, desfaça os ajustes, apague o `ssp.exe` e a pasta `%LOCALAPPDATA%\ssp`.

## Privacidade

Sem conta, sem anúncio e sem coleta de dados. O ssp só usa a internet quando você procura ou baixa um driver, ou abre o site de um fabricante.

## Conferir o arquivo

SHA-256 da versão 1.0.0:

```
7c35715a2f179a951fbea2cf5306e53537ef5e5bdcfae86b489083a16f06baec  ssp.exe
19af5e9ce69c83f73cfea0824f90cf3f1692eadceae7b8e3cdbec362966e91b3  ssp-1.0.0-windows.zip
```

## Licença

Gratuito e de código fechado. Todos os direitos reservados. Este repositório tem só a página e os downloads. As partes de outras pessoas estão em [licencas.txt](licencas.txt). As marcas e as capas dos jogos são dos donos delas.

<p align="center"><a href="https://github.com/3hic/ssp-optimizer/releases/latest/download/ssp.exe"><img src="imagens/baixar.png" width="420" alt="Baixar o ssp para Windows"></a></p>

Feito por w/roubafintech
