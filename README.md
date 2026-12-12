# SFIBM 1.25.1 — versão corrigida e testada (Linux x86_64)

> Veja `Reports/RELATORIO_FINAL.md`. **Comprovado em execução: Linux x86_64.** Windows 32/64: compilado, *não executado*. macOS e Linux 32 bits: *não gerados*. Joystick: implementado, *só testado com eventos sintéticos*.
> Controles: `Documentation/CONTROLES.md` · Instalação: `Documentation/INSTALL.md` · Histórico: `Reports/HISTORICO_CORRECOES.md`.

---
(texto anterior, de versões passadas — pode conter afirmações superadas pelos relatórios acima)

# SFIBM 1.25 — Street Fighter II IBM (port SDL 1.2)

Pacote auditado. **Leia `Reports/RELATORIO_AUDITORIA.md` primeiro**: ele diz, plataforma por plataforma, o que foi de fato verificado e o que não foi.

## Estado real em uma tabela
| Item | Estado |
|---|---|
| Código-fonte (`Source/`) | completo; **idêntico** ao do ZIP recebido (não alterado) |
| Executáveis Windows 32/64, Linux, DEB, RPM, ZIP/instaladores | **herdados** do ZIP recebido; consistência interna verificada (arquitetura, DLLs, hashes); **não recompilados nem executados nesta auditoria** |
| macOS | **sem binário** (script pronto, nunca executado) |
| Correções de código | 2 patches prontos em `Source/patches/`, **ainda não aplicados** porque não foi possível recompilar |
| Gamepad/joystick | **não implementado** no código (só teclado) |

## Jogar
- **Windows:** `Windows/win64/SFIBM_Setup_win64.exe` (ou `win32/`), ou descompacte `SFIBM_Portable_*.zip` e abra `SFIBM.exe`. Nunca testado em Windows real.
- **Linux:** `sudo apt install libsdl1.2-compat libsdl-mixer1.2` (ou `libsdl1.2debian`); depois `tar xzf Linux/SFIBM-1.25-linux-x86_64-portable.tar.gz && ./sfibm-1.25/sfibm`, ou `sudo dpkg -i Linux/sfibm_1.25_amd64.deb`.
- **A partir do fonte:** `bash Scripts/build_linux.sh && make -C Source run`.

## Estrutura
`Source/` fonte, Makefile, CMake, empacotamento, patches · `Assets/` recursos do jogo (207 arquivos, nomes em minúsculas) · `Windows/` `Linux/` `macOS/` binários e pacotes · `Scripts/` build/limpeza/pacote/testes · `Tests/` · `Reports/` · `Documentation/` · `LICENSES/`.

Detalhes: `Documentation/` (INSTALL, COMPILAR, COMPATIBILIDADE, DEPENDENCIAS, TESTES, LICENCAS).
