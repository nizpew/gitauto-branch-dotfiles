
# README

## Script: `gitauto-branch-dotfiles.sh`

Este script automatiza a criação de uma nova branch em um repositório Git, copia arquivos de configuração do sistema local e gera scripts de instalação de pacotes usando o `tgpt`. Ele também limpa o histórico do Git removendo arquivos grandes ou sensíveis relacionados ao VSCodium e Cursor antes de forçar o push para o GitHub.

---

## ⚙️ Funcionalidades

1. **Criação de branch**

   * O script cria uma nova branch no repositório Git especificado com o nome fornecido como argumento.
   * Troca para a nova branch automaticamente.

2. **Copiar arquivos do sistema**

   * Copia todos os arquivos de `/usr/local/bin` para `usr/local/bin` dentro do repositório.
   * Remove arquivos grandes específicos para evitar problemas de push.
   * Copia o arquivo de configuração do Zsh (`~/.zshrc`) para o repositório.
   * Copia todo o diretório de configuração do usuário (`~/.config`) para o repositório.

3. **Remover arquivos sensíveis**

   * Remove arquivos que contêm tokens ou chaves (como `gittoken` e `openrouterkey`) antes do commit.
   * Remove históricos relacionados ao VSCodium e Cursor usando `git filter-repo`.

4. **Gerar scripts de instalação**

   * Gera scripts bash para instalação de pacotes Snap e APT usando `tgpt`:

     * `optionals-snap.sh`
     * `optionals-apt.sh`
     * `optionals.sh`

5. **Commit e push**

   * Adiciona todas as alterações, cria um commit e força o push da branch para o GitHub.
   * Aplica `git filter-repo` novamente para garantir que arquivos grandes ou sensíveis não estejam mais no histórico antes do push final.

---

## 💻 Como usar

1. Salve o script como `gitauto-branch-dotfiles.sh` (ou outro nome desejado).
2. Dê permissão de execução:

   ```bash
   chmod +x gitauto-branch-dotfiles.sh
   ```
3. Execute o script passando o nome da branch como argumento:

   ```bash
   ./gitauto-branch-dotfiles.sh 2025-10-01
   ```

> **Nota:** O argumento `$1` é obrigatório e será o nome da nova branch criada.

---

## ⚠️ Avisos de segurança

* O script **copia arquivos de configuração sensíveis** (`~/.zshrc`, `~/.config`) para o repositório. Certifique-se de que nenhum token ou senha esteja presente nesses arquivos antes de executar.
* Arquivos grandes e relacionados a VSCodium/Cursor são removidos do histórico usando `git filter-repo` para evitar bloqueios do GitHub.
* Sempre verifique os scripts gerados pelo `tgpt` antes de rodá-los.

---

## 📦 Dependências

* `git`
* `tgpt`
* `git-filter-repo`
* `sudo` (para copiar/remover arquivos em `/usr/local/bin`)
* `snap` e `apt` (para gerar scripts de instalação)

---

## 🔄 Fluxo resumido do script

1. Verifica argumento da branch.
2. Remove clone antigo do repositório.
3. Clona o repositório e cria nova branch.
4. Copia arquivos de `/usr/local/bin`, `.zshrc` e `.config`.
5. Remove arquivos grandes e tokens sensíveis.
6. Gera scripts de instalação de pacotes.
7. Limpa o histórico de arquivos grandes do VSCodium e Cursor.
8. Commit e push da branch para o GitHub.
