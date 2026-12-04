# Instalação no Windows

O primeiro instalador para o GitHub está em revisão. Use este guia quando houver um pacote autorizado para você.

1. Quando a build for publicada na [página de Releases](../../../releases), baixe o pacote e o arquivo `.sha256` da mesma versão.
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
