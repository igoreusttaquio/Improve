# improve: ícone "Seleção nítida"

Um trecho de texto selecionado: o realce em limão, uma linha de texto e as duas alças de seleção, agora grossas o bastante para ler em 16 px.

## Arquivos

| Arquivo | Uso |
|---|---|
| `svg/improve-app-icon.svg` | Ícone principal (instalador, dock, Alt+Tab, 48 px ou mais) |
| `svg/improve-app-icon-small.svg` | Versão para 16–32 px: sem a linha interna e com alças mais grossas |
| `svg/improve-glyph-mono.svg` | Glifo da bandeja em `#161614` (barra clara) |
| `svg/improve-glyph-light.svg` | Glifo da bandeja em `#F2F2EC` (barra de tarefas escura do Windows) |
| `svg/improve-glyph-template.svg` | Glifo preto para template image do macOS |
| `png/` | Ícone em 16, 24, 32 (versão small), 48, 64, 128, 256, 512 e 1024 px |
| `tray/` | Glifos em 16, 20, 24, 32, 40 e 48 px nas três cores |
| `tray/improve-trayTemplate.png` e `@2x` | Bandeja do macOS (o sistema pinta conforme o tema) |
| `improve.ico` | Windows (16 a 256 px, já com a versão small nos tamanhos pequenos) |
| `improve.icns` | macOS |

## Avalonia

- Ícone da janela e do app: `Icon="avares://improve/Assets/improve.ico"`; no `.csproj`, `<ApplicationIcon>Assets\improve.ico</ApplicationIcon>`.
- Bandeja (`TrayIcon`): no Windows use `improve-glyph-light` com a barra escura e `improve-glyph-mono` com a clara (detecte pelo tema do sistema). No macOS use `improve-trayTemplate.png` e marque como template.
- Cores: fundo em degradê `#22221F → #111110`, realce `#D6F76A → #B4E21F`, alças `#F2F2EC`, linha `#161614`. As mesmas do ícone anterior.
