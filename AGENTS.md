# Android Emulator Kit

Scripts que criam um emulador Android no Windows e abrem um site no Chrome dele, com o DevTools completo no PC. Dispensa
Android Studio e acesso de administrador, e funciona atrás de proxy corporativo.

**Stack:** PowerShell 5.1+, Android SDK e adb. Só Windows.

## Estrutura

- `setup.ps1`: baixa o SDK e cria o emulador (uma vez).
- `open.ps1`: sobe o emulador e abre uma URL.
- `start.ps1`: só sobe o emulador.
- `inspect.ps1`: apoio à inspeção.
- `config.ps1`: configuração comum.

## Comandos

```bash
./setup.ps1                # cerca de 1,5 GB de download
./open.ps1 localhost:3000  # abre o servidor local no Android
./start.ps1 -Headless      # sem janela
```

## Cuidados

- Mantenha compatibilidade com o PowerShell 5.1.
- Não exija administrador nem altere o Java do sistema.
- `start.ps1 -Wipe` apaga os dados do emulador.
- Atualize os dois READMEs (inglês e português) juntos.

## Documentos

- [README.pt-BR.md](README.pt-BR.md): guia completo.
- [README.md](README.md): versão em inglês.
