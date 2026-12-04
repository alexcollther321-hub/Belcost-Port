# Instalação no Windows

O executável do Belcost Hub é distribuído separadamente no GitHub. Para concluir a instalação, é necessário ter uma pasta `BELCOST` de origem autorizada e compatível com a versão exata do instalador.

1. Na [release 1.2.5](../../../releases/tag/v1.2.5), baixe **Belcost-Hub-Setup-1.2.5.exe** e **Belcost-Hub-Setup-1.2.5.exe.sha256**.
2. No PowerShell, compare o resultado de `Get-FileHash -Algorithm SHA256 -LiteralPath '.\Belcost-Hub-Setup-1.2.5.exe'` com a soma publicada.
3. Coloque sua pasta `BELCOST` autorizada ao lado do instalador.
4. Feche o jogo e o launcher em uso. Abra o instalador, conclua a instalação e inicie pelo Belcost Hub.
5. Na Biblioteca do launcher, selecione a pasta da sua cópia compatível e o motor. Use a [ativação](ACTIVATION.md) quando solicitado.

## Saves em atualizações

Para a instalação estável, os saves ficam abaixo de:

```text
%LOCALAPPDATA%\MenorOdio\BelcostHub\player\game-data\7952987A\saves
```

Cada conta do Windows resolve `%LOCALAPPDATA%` para sua própria pasta. Mantenha as subpastas do jogo e do perfil. Ao atualizar ou recuperar dados, trabalhe com o jogo fechado e guarde uma cópia da árvore de saves. Se houver dados conflitantes de instalações antigas, procure `save-recovery` dentro de `player`.
