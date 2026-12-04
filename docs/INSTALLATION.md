# Instalação no Windows

1. Abra a [página de Releases](../../../releases) e baixe o pacote autorizado e o arquivo `.sha256` da mesma versão. Até a primeira publicação, acompanhe a disponibilidade no [Portal Menor Ódio](https://menor-odio-belcost.alexcollther-321.chatgpt.site/#biblioteca).
2. No PowerShell, compare o resultado de `Get-FileHash -Algorithm SHA256 -LiteralPath '.\BELCOST-PORT-1.2.5.zip'` com a soma publicada.
3. Extraia o **ZIP inteiro** em uma pasta. Mantenha `BELCOST` ao lado de **Belcost Hub.exe**.
4. Feche o jogo e o launcher em uso. Abra o instalador, conclua a instalação e inicie pelo Belcost Hub.
5. Na Biblioteca do launcher, selecione a pasta da sua cópia compatível e o motor. Use a [ativação](ACTIVATION.md) quando solicitado.

## Saves em atualizações

Para a instalação estável, os saves ficam abaixo de:

```text
%LOCALAPPDATA%\MenorOdio\BelcostHub\player\game-data\7952987A\saves
```

Cada conta do Windows resolve `%LOCALAPPDATA%` para sua própria pasta. Mantenha as subpastas do jogo e do perfil. Ao atualizar ou recuperar dados, trabalhe com o jogo fechado e guarde uma cópia da árvore de saves. Se houver dados conflitantes de instalações antigas, procure `save-recovery` dentro de `player`.
