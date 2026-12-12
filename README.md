# TK2000 Unified 09 — Community Beta 1

Emulador do TK2000 para preservação, desenvolvimento de jogos, diagnóstico e experimentação. Versão 09 homologada pelo usuário em 11/12/2026.

## Download e estado da distribuição

- [Código-fonte correspondente à versão 09](downloads/TK2000-Unified-09-source.zip) — pacote de fontes gerado pela compilação homologada (135.342 bytes).
- SHA-256: `f7688dd9355ebd602b9a56b99fb329f5e7e0c8799102481191da1f4f83bef0a6`.
- **[Pacote completo para Windows — pronto para executar](downloads/TK2000-UNIFIED-COMMUNITY-BETA1-PUBLIC.zip)** (1.601.300 bytes): executável, SDL2, firmware, fontes correspondentes, licenças e manual em português. Descompacte e execute `PUBLIC/Runtime/TK2000.exe`.
- SHA-256 do pacote Windows: `e2b47b2311cea9e364e6a7bba7e3883905075c2c2e019ed781f525054eecf7a4`.
- [Checksums SHA-256](downloads/SHA256SUMS).

## Recursos

- 64 KB originais, expansão de 64 KB (128 KB totais) ou 128 KB (192 KB totais).
- Configuração persistente, alteração de RAM no próximo início ou reinício imediato, restauração de fábrica e início sem preferências salvas.
- Mockingboard estéreo R3, alto-falante original independente e modo legado.
- Disk II, fitas CT2, joystick, captura de impressora e diferentes apresentações de vídeo.
- Depurador 6502, importação/exportação de memória e extração de BASIC.

## Primeiros passos

No pacote Windows, mantenha TK2000.exe, SDL2.dll e Firmware_Disco.rom juntos em pasta local gravável. Não é necessário executar como administrador. F3 abre a configuração; F2 abre o depurador; F4 abre fita; F5 reinicia CPU; F6/F7 selecionam discos; F8 alterna tela cheia; F9 alterna scanlines. Consulte o menu para outras funções.

Para Mockingboard com Disk II, use R3 (C0C0/C0D0). O modo legado C100/C180 conflita com o firmware do disco. Desligue o alto-falante original para ouvir somente a Mockingboard; após reset, confira e reative a placa se necessário. Use cópias de discos para testes de gravação.

## Compilação

Extraia o ZIP de fontes. A receita Windows está em tools/build-windows.sh; requer LLVM-MinGW e SDL2 de arquitetura correspondente. Consulte o arquivo LICENSE e os avisos de terceiros incluídos. Em Linux, use CMake e SDL2 de desenvolvimento. O pacote não inclui jogos inéditos ou mídias privadas.

## Evidências e limites

Regressões Linux e smoke tests Windows passaram; os três perfis de RAM e a persistência de preferências foram testados. O usuário confirmou reinício imediato, próximo início, início sem preferências e restauração de fábrica. Aceitação física da expansão, CT2 e demais cenários de uso não deve ser presumida: esta é uma beta comunitária. Relate problemas com versão, sistema operacional, configuração, passos de reprodução e resultado.

## Créditos e agradecimentos

Base de emulação: Fábio Belavenuto (FBLabs) e contribuições de Tabajara Labs.

Integração e desenvolvimento: José Albuquerque (Phantomas), Oficina dos Clássicos e SASI — Só Assim Sai Isso.

Agradecimentos especiais aos amigos que ajudaram nesta caminhada:

- **Marlos Vasconselos**
- **Alexandre Tabajara**
- **Cláudio Moisés**

### Patrocínio e apoio permanente

**Alexandre Simonka** — nosso patrocinador de sempre, presente nas iniciativas da Oficina dos Clássicos. Muito obrigado pelo apoio contínuo à preservação e evolução da retrocomputação.

## Licenças

O código do simulador mantém os avisos GPL dos autores e as licenças dos componentes de terceiros (incluindo EMU2149). A procedência histórica dos firmwares não constitui declaração de domínio público.

Preservar também é evoluir!
